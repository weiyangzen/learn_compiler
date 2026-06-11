# Research: sources/bpf-next/arch/powerpc/platforms/8xx/mpc885ads.h

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/8xx/mpc885ads.h`
- Purpose/role: BCSR bit definitions for MPC885ADS support, mirroring the MPC86xADS header plus `fsl_soc.h` include.
- Key symbols/deps: same `BCSR1_*`, `BCSR4_*`, `BCSR5_*` masks.
- Risks/study notes: used by board setup to drive PHY resets, serial muxing, and USB/Ethernet enables.
