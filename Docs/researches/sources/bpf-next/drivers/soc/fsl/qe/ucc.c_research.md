# Research: sources/bpf-next/drivers/soc/fsl/qe/ucc.c

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/fsl/qe/ucc.c`
- Purpose: shared QE UCC mux/clock routing helpers for management, Rx/Tx clock source selection, grant/breakpoint muxing, and TDM clock/sync routing.
- Important symbols/config: `ucc_set_qe_mux_mii_mng()`, `ucc_set_type()`, `ucc_set_qe_mux_rxtx()`, `ucc_set_tdm_rxtx_clk()`, `ucc_set_tdm_rxtx_sync()`; large switch tables encode valid clock-source combinations per UCC/TDM.
- Dependencies/integration: works directly on global QE IMMR mux registers (`qe_immr->qmx`) and uses shared lock `cmxgcr_lock`; consumed by UCC slow/fast and TSA code.
- Risks/study notes: validity is table-driven by hardcoded switch statements, so unsupported pairings fail with `-ENOENT`/`-EINVAL`; this file is pure low-level plumbing and assumes callers already know whether a port is in TSA or NMSI mode.
