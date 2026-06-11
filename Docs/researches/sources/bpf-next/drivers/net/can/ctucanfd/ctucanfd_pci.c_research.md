# Research: sources/bpf-next/drivers/net/can/ctucanfd/ctucanfd_pci.c

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/ctucanfd/ctucanfd_pci.c`
PCI frontend for CTU CAN FD boards, including multi-core devices sharing one PCI function. It enables the device, optionally enables MSI, maps BARs, detects core count through a BAR0 ID/Cra area, stores per-board state in `struct ctucan_pci_board_data`, and calls `ctucan_probe_common()` once per core while linking their `ctucan_priv` instances on `ndev_list_head`. Dependencies are the shared CTU core plus PCI resource/MSI helpers and platform PM ops via `SIMPLE_DEV_PM_OPS`. Risk: the early error path unmaps `cra_addr`, which may be `bar0_base + CTUCAN_BAR0_CRA_BASE` rather than the original mapping base, so the cleanup pairing deserves scrutiny.
