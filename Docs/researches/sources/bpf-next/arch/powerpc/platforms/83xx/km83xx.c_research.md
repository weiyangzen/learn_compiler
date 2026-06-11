# Research: sources/bpf-next/arch/powerpc/platforms/83xx/km83xx.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/83xx/km83xx.c`
Purpose: Keymile 83xx board support, chiefly shared 83xx arch bring-up plus optional QE `par_io` configuration and an MPC8360E RGMII erratum workaround. Important symbols: `quirk_mpc8360e_qe_enet10()`, `mpc83xx_km_setup_arch()`, supported `board[]`, and probe `mpc83xx_km_probe()`. Dependencies include common 83xx setup, FSL PCI, QE/par_io APIs, OF resource mapping, and SVR revision reads. Integration role: selects Keymile boards by compatibility and augments generic arch setup with QE pin programming and the erratum-specific register writes when `ucc_geth` is present. Risks/study notes: the quirk hardcodes IMMR offsets and revision-specific register patterns, so it is narrowly targeted and should not be generalized casually.
