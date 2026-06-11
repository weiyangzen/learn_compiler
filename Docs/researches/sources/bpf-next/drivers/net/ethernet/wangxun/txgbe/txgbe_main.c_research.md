# Research: sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_main.c

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_main.c`
- Main PF driver for 10/25/40GbE TXGBE devices: PCI probe/remove, queue/resource lifecycle, phylink/media bring-up, PTP, FDIR, SR-IOV hookup, UDP tunnel offload registration, and service subtasks for module/link management.
- Important symbols: `txgbe_probe`, `txgbe_open/close`, `txgbe_up/down`, `txgbe_setup_tc`, `txgbe_do_reset`, `txgbe_service_task`, `txgbe_sw_init`, plus `.sriov_configure = wx_pci_sriov_configure`.
- Depends on extensive common libwx functionality and TXGBE-specific subsystems: IRQ domain code, AML module control, PHY init, FDIR, EEPROM validation, and media-type decoding.
- Risks/study notes: service work is flag-driven (`WX_FLAG_NEED_MODULE_RESET`, `WX_FLAG_NEED_LINK_CONFIG`) and central to AML link bring-up. Reset and close paths must coordinate PTP, phylink, FDIR, and SR-IOV state. Probe allocates `struct txgbe` only after hardware/EEPROM validation, so early failures leak less chip-private state than common state.
