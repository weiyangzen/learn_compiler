# Research: sources/bpf-next/drivers/ufs/host/tc-dwc-g210.h

Source group: `group-003395-2cd3d8dfa68f`
Grouped report: `Docs/researches/groups/group-003395-2cd3d8dfa68f_research.md`

## `sources/bpf-next/drivers/ufs/host/tc-dwc-g210.h`
- Purpose: tiny public header for the shared G210 configuration routines.
- Important symbols: forward declaration of `struct ufs_hba` and prototypes for `tc_dwc_g210_config_40_bit()` / `_20_bit()`.
- Dependencies/integration: included by both PCI and platform glue to bind the shared PHY setup functions into their variant ops.
- Risks: minimal; the interface surface is intentionally narrow.
- Study notes: the header confirms the shared implementation boundary for the test-chip family.
