# Research: sources/bpf-next/arch/powerpc/platforms/8xx/mpc86xads_setup.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/8xx/mpc86xads_setup.c`
- Purpose/role: MPC86xADS board setup with CPM pin mux, clock routing, and BCSR enablement of serial/Ethernet.
- Key symbols/deps: `mpc866ads_pins[]`, `init_ioports()`, `mpc86xads_setup_arch()`, BCSR mapping `"fsl,mpc866ads-bcsr"`, `clrbits32()` on serial/Ethernet enable bits.
- Risks/study notes: a classic 8xx board file; direct BCSR changes gate external interfaces, so DT node presence is essential.
