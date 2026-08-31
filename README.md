# TDA4VM ADAS ECU Cybersecurity Requirements

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)

A collection of automotive cybersecurity requirements documents for a TDA4VM (TI Jacinto 7 /
J721E) ADAS ECU. It's a learning and interview-prep resource for grounding automotive
cybersecurity concepts in real hardware/firmware facts (TI TISCI mailbox APIs, DMSC, SA2UL,
TIFS, eFuse/OTP, etc.) rather than generic textbook descriptions, following established
standards vocabulary (ISO 21434, ISO 14229 UDS, AUTOSAR SecOC).

## Purpose

"Requirements traceability" here means every requirement ID in every `TDA4VM_*_Requirements.md`
document can be traced back to a TARA (Threat Analysis and Risk Assessment) risk-treatment
decision, and forward through a fixed ID chain - CSG → FSC → FSR → SYSR → TSC → TSR → HWR/SWR →
HSI - down to a concrete register/API/message-level contract. The [traceability-matrix
skill](.github/skills/traceability-matrix) and [requirements-review
skill](.github/skills/requirements-review) in this repo cross-check that every ID is declared,
referenced consistently across documents, and free of orphaned or colliding IDs.

## Live Site

🔗 **[https://vinodneelakantam.github.io/Sec_Concepts_Req_tracability/](https://vinodneelakantam.github.io/Sec_Concepts_Req_tracability/)**

Rendered docs with navigation and Mermaid diagrams, published via GitHub Pages (Jekyll) from
`main`.

## What's in here

Each `TDA4VM_*_Requirements.md` document covers one security concept end-to-end through six
sections, tracing requirements from a TARA risk-treatment decision down to the hardware/software
interface:

1. **Functional Security Concept** - CSG (cybersecurity goal), FSC (strategy), FSR (decomposed
   requirements).
2. **System Requirements and System Static Architecture** - entities, trust boundaries, `SYSR-*`.
3. **Technical Security Concept** - TSC (how, functionally), TSR (how, at a concrete TDA4VM
   mechanism level).
4. **Hardware Requirements and Hardware Static Architecture** - `HWR-*`.
5. **Software Requirements and Software Static & Dynamic Architecture** - `SWR-*` and sequence
   diagrams for the security-relevant flows.
6. **Hardware-Software Interface (HSI)** - the register/API/message-level contract, `HSI-*`.

Each ID derives from the one before it, in order:

```mermaid
graph LR
    TARA["TARA (Threat Analysis and Risk Assessment)"] --> CSG["CSG (Cybersecurity Goal)"]
    CSG --> FSC["FSC (Functional Security Concept)"]
    FSC --> FSR["FSR (Functional Security Requirements)"]
    FSR --> SYSR["SYSR (System Requirement)"]
    SYSR --> TSC["TSC (Technical Security Concept)"]
    TSC --> TSR["TSR (Technical Security Requirements)"]
    TSR --> HWR["HWR (Hardware Requirement)"]
    TSR --> SWR["SWR (Software Requirement)"]
    HWR --> HSI["HSI (Hardware-Software Interface)"]
    SWR --> HSI
```

## Repo structure

| Path | Covers |
|---|---|
| [`index.md`](index.md) | Site home / ECU selector |
| [`Parking/index.md`](Parking/index.md) | Parking Assist / Surround View System (SVS) ECU: links to all nine `TDA4VM_*_Requirements.md` docs (secure/authentic boot, JTAG, SecureAccess, SecOC, secure logging, OTA/FOTA/SOTA, secure reprogramming, RTMD, secure storage) plus the TARA dashboard |
| [`Parking/Vulnerability_Analysis/`](Parking/Vulnerability_Analysis) | Vulnerability management process requirements doc and the SVS/Parking Assist vulnerability analysis report + evidence |
| [`Parking/TARA/Ref/`](Parking/TARA/Ref) | TARA dashboard (HTML) |
| [`SDV/index.md`](SDV/index.md) | Software Defined Vehicle ECU section (content TBD) |
| [`_layouts/default.html`](_layouts/default.html), [`_config.yml`](_config.yml) | Jekyll layout and site configuration used to render this repo as the GitHub Pages site |
| [`assets/diagrams/`](assets/diagrams) | Rendered Mermaid sequence diagrams (PNG) embedded in the requirements docs |
| [`tools/`](tools) | Build scripts: static single-file HTML export and Mermaid diagram rendering |

## Viewing the site locally

The site is a Jekyll project (see `_config.yml` and `_layouts/default.html`), so the easiest way
to browse it locally with the same navigation/rendering as the live site is:

```sh
bundle exec jekyll serve
```

then open `http://localhost:4000/Sec_Concepts_Req_tracability/` in a browser. Without Jekyll
installed, you can still read every document directly as Markdown (`index.md`,
`Parking/index.md`, `Parking/TDA4VM_*_Requirements.md`, `SDV/index.md`) in any editor or Markdown
viewer, or download the fully self-contained offline HTML export described below.

## Offline single-file export

Every push to `main` builds a single self-contained HTML file - all docs and diagrams
inlined as base64, no internet/CDN/repo checkout needed to view it. Go to the
[`latest-build` release](https://github.com/vinodneelakantam/Sec_Concepts_Req_tracability/releases/tag/latest-build)
and download `TDA4VM_Full_Requirements_Static.html` under **Assets** - it opens directly in
any browser, fully offline. (Building it yourself, and per-commit `build-<short-sha>` tags,
are documented in [tools/build-static-html/README.md](tools/build-static-html/README.md).)

## Repo tooling

The [.github/skills](.github/skills) folder contains Copilot skill files that encode the
domain knowledge and workflows used to write and maintain these documents (grounded TI
TDA4VM/TISCI facts, the requirement taxonomy, doc scaffolding, review checklists, a
traceability matrix, ISO 21434 TARA rationale, and interview Q&A generation).

## Intended use

Not a product specification for a real vehicle program - a self-contained knowledge base for
studying automotive cybersecurity engineering (requirements writing, TARA-based rationale, and
TI TDA4VM-specific security mechanisms) in a realistic, traceable format.

