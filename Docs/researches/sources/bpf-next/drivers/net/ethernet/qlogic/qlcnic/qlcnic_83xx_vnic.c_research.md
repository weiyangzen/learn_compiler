# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_83xx_vnic.c

Source group: `group-002626-da71859bf5dc`
Grouped report: `Docs/researches/groups/group-002626-da71859bf5dc_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_83xx_vnic.c`
- Purpose: 83xx virtual-NIC mode support, including enabling/disabling vNIC operation, selecting management/privileged/non-privileged roles, and per-role initialization.
- Important symbols/configuration: `qlcnic_83xx_enable_vnic_mode()`, `qlcnic_83xx_disable_vnic_mode()`, `qlcnic_83xx_set_vnic_opmode()`, `qlcnic_83xx_config_vnic_opmode()`, `qlcnic_83xx_check_vnic_state()`, and the three init paths `*_mgmt_vnic`, `*_privileged_vnic`, `*_non_privileged_vnic`.
- Dependencies: reads/writes `QLC_83XX_VNIC_STATE` and `QLC_83XX_DRV_OP_MODE`, depends on `qlcnic_83xx_idc_ready_state_entry()` / `qlcnic_83xx_idc_vnic_pf_entry()` from the init file, and on generic helpers for PCI/NPAR/eSwitch/default offload setup.
- Integration role: plugs into `qlcnic_83xx_configure_opmode()` by assigning `adapter->nic_ops->init_driver` and `ahw->idc.state_entry`, so later IDC polling and driver bring-up follow the right vNIC role.
- Risks and study notes: role selection is firmware-register driven and silently treats `QLC_83XX_DEFAULT_OPMODE` as management; `vnic_wait_limit` is a simple countdown used in two places and can fail initialization due to timing rather than hard errors; management-mode init mutates global function opmode under the driver lock, so ordering against other functions matters.
