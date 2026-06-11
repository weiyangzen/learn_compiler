# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_err.h

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_err.h`
- Purpose: declarations for reset/error handling entrypoints.
- Important symbols/config: exposes `hbg_set_pci_err_handler()`, `hbg_reset()`, `hbg_rebuild()`, and `hbg_err_reset()`.
- Dependencies/integration: used by main, IRQ, and ethtool reset code.
- Risks/study notes: defines the boundary between ordinary control paths and hard reset/AER recovery.
