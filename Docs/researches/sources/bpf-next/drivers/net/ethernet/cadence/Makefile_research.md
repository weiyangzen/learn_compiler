# Research: sources/bpf-next/drivers/net/ethernet/cadence/Makefile

Source group: `group-002422-78c8d685ddb1`
Grouped report: `Docs/researches/groups/group-002422-78c8d685ddb1_research.md`

## `sources/bpf-next/drivers/net/ethernet/cadence/Makefile`
- Builds `macb.o` from `macb_main.o` and conditionally `macb_ptp.o` when `CONFIG_MACB_USE_HWSTAMP=y`.
- Exposes two final modules/objects: `macb.o` for the main platform driver and `macb_pci.o` for the PCI wrapper.
- Integration role: confirms the code split. `macb_main.c` is always the core, `macb_ptp.c` is a feature augmentation, and `macb_pci.c` is a transport wrapper.
- Risk/study note: PTP support is compiled into the same `macb` object rather than a separate loadable dependency, so ABI/layout in `macb.h` must stay consistent across both build variants.
