# Research: sources/bpf-next/arch/powerpc/platforms/8xx/mpc86xads.h

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/8xx/mpc86xads.h`
- Purpose/role: BCSR bit definitions for MPC86xADS board support.
- Key symbols/deps: `BCSR1_*`, `BCSR4_*`, `BCSR5_*`.
- Risks/study notes: header only, but these masks drive board reset/power/PHY enable logic in setup code.
