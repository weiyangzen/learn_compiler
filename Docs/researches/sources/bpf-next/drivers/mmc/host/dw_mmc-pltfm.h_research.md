# Research: sources/bpf-next/drivers/mmc/host/dw_mmc-pltfm.h

Source group: `group-002317-c76e4ace749c`
Grouped report: `Docs/researches/groups/group-002317-c76e4ace749c_research.md`

## `sources/bpf-next/drivers/mmc/host/dw_mmc-pltfm.h`
- Purpose: public declarations for the DW platform wrapper and shared PM ops.
- Important symbols/config: `dw_mci_pltfm_register()`, `dw_mci_pltfm_remove()`, `dw_mci_pmops`.
- Dependencies: consumers are the various `dw_mmc-*.c` adapter drivers.
- Integration role: narrow interface between SoC wrappers and the shared platform/core implementation.
- Risks: none in this header itself; it is purely declarative.
- Study notes: use alongside `dw_mmc.h` to see what SoC drivers are allowed to override.
