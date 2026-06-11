# Research: sources/bpf-next/drivers/soc/fsl/guts.c

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/guts.c`
- Purpose: identifies QorIQ SoC family/revision/serial information from the GUTS/DCFG block and registers it on the Linux SoC bus.
- Important symbols: `fsl_soc_die[]` maps SVR masks to die names; `fsl_guts_get_soc_uid()` optionally reads a unique ID from an SFP block; `fsl_guts_init()` maps DCFG, reads SVR with optional little-endian access, formats `soc_device_attribute`, and registers it.
- Dependencies/integration: DT matching via `fsl_guts_of_match[]`; `linux/fsl/guts.h` provides `struct ccsr_guts`; `soc_device_match()` consumers like `dpio-driver.c` depend on the resulting family strings.
- Risks: family matching is string-based and table-maintained; serial number support exists only for visibles like LS1028A via `match->data`; manual allocation/freeing on error.
- Study notes: this file is the bridge from raw SVR to the user-visible `family` strings later used for DPIO stashing policy.
