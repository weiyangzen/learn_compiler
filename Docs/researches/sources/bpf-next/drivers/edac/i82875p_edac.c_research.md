# Research: sources/bpf-next/drivers/edac/i82875p_edac.c

Source group: `group-001281-e17e2251de90`
Grouped report: `Docs/researches/groups/group-001281-e17e2251de90_research.md`

## `sources/bpf-next/drivers/edac/i82875p_edac.c`
- Purpose: Intel 82875P/E7210 DDR EDAC driver that reads normal PCI status registers plus hidden MMIO state exposed through “overflow device” function 6.
- Key symbols: `struct i82875p_pvt` stores the overflow PCI device and BAR mapping; `i82875p_setup_overfl_dev()` unhides/scans device 6; `I82875P_DRC`, `I82875P_DRB`, `I82875P_EAP`, `I82875P_ERRSTS` drive topology/error handling.
- Dependencies/integration: PCI driver with manual fallback probing, EDAC `csrow/channel` layering, and polling via `i82875p_check`; `dual_channel_active()` changes geometry and per-channel page accounting.
- Risks/study notes: exposing hidden device 6 by writing config register `0xf4` is BIOS/platform-sensitive; CE/UE race is handled heuristically by re-reading status; row lookup is not range-checked; cleanup behavior depends on whether the device was reached through normal probe or fallback `pci_get_device()` path.
