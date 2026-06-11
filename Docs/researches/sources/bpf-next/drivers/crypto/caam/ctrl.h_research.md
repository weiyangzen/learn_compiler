# Research: sources/bpf-next/drivers/crypto/caam/ctrl.h

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/ctrl.h`
- Purpose: minimal public control-plane header.
- Important symbols: only exports `extern bool caam_dpaa2;`.
- Dependencies: none beyond the include guard.
- Integration role: lets other CAAM modules query whether the controller detected a DPAA2 environment without pulling in `intern.h`.
- Risks: the header deliberately exposes very little; most controller state remains private, so readers must use `intern.h` for real internal interactions.
- Study notes: this file mainly marks the intended public boundary of the controller backend.
