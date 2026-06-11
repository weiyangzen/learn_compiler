# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_83xx_init.c

Source group: `group-002626-da71859bf5dc`
Grouped report: `Docs/researches/groups/group-002626-da71859bf5dc_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_83xx_init.c`
- Purpose: core 83xx bring-up, reset, firmware restart, IDC state-machine polling, POST handling, and operating-mode selection for the `qlcnic` adapter.
- Important symbols/configuration: packed reset-template structs (`qlc_83xx_reset_hdr`, `qlc_83xx_entry_hdr`, `qlc_83xx_poll`, `qlc_83xx_rmw`), reset opcodes (`QLC_83XX_OPCODE_*`), IDC state strings and transitions, `qlcnic_83xx_idc_poll_dev_state()`, `qlcnic_83xx_restart_hw()`, `qlcnic_83xx_configure_opmode()`, `qlcnic_set_vxlan_port()`, `qlcnic_set_vxlan_parsing()`.
- Dependencies: heavy use of hardware register access helpers (`QLCRDX`, `QLCWRX`, `QLCRD32`, `QLC_SHARED_REG_RD32/WR32`), firmware/mailbox helpers, SR-IOV helpers, DCB helpers, and delayed work; relies on `adapter->ahw`, `adapter->nic_ops`, and IDC status bits being initialized elsewhere.
- Integration role: this is the 83xx control plane. It decides when firmware is healthy, when to detach/reattach the netdev, which function owns reset, whether to boot from flash vs host firmware file, and whether the adapter runs default NIC mode or vNIC mode.
- Risks and study notes: concurrency is central here because many helpers optionally take the driver lock and also mutate shared IDC registers; timeout-based recovery paths may leave partially updated state; the reset-template executor trusts flash-provided instruction layout and packed endianness; `qlcnic_83xx_reset_template_checksum()` is worth close review because its success condition is non-obvious; `need_quiesce` and `quiesce` handlers are effectively placeholders.
