# Research: sources/bpf-next/drivers/usb/host/ehci-sysfs.c

Source group: `group-003432-bf1bc67d02f5`
Grouped report: `Docs/researches/groups/group-003432-bf1bc67d02f5_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-sysfs.c`
- Purpose/key symbols: Sysfs surface for EHCI runtime tuning and inspection: `companion` shows/sets ports handed to companion controllers via `set_owner()`, and `uframe_periodic_max` shows/adjusts the per-microframe periodic bandwidth cap. `create_sysfs_files()` suppresses `companion` for integrated-TT controllers.
- Dependencies/integration/risks: Depends on `ehci_hcd` port bitmaps, `HCS_N_PORTS`, core lock protection for bandwidth updates, and the root-hub/companion ownership mechanism. Main risk is user-triggered runtime reconfiguration: invalid periodic cap reductions are guarded, but port ownership changes can disrupt live devices by design.
