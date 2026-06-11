# Research: sources/bpf-next/arch/powerpc/platforms/8xx/ep88xc.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/8xx/ep88xc.c`
- Purpose/role: Embedded Planet EP88xC board support including CPM pinmux and BCSR-controlled PHY/SCC enabling.
- Key symbols/deps: `ep88xc_pins[]`, `ep88xc_setup_arch()`, global `ep88xc_bcsr`, BCSR bit macros for SCC2/PHY/USB.
- Risks/study notes: setup directly powers/enables PHYs through BCSR writes; USB-related pin definitions exist but visible setup only toggles SCC2 and PHY enables.
