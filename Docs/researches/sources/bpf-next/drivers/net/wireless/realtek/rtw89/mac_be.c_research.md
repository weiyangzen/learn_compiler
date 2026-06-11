# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/mac_be.c

Source group: `group-002895-b0cbd688993b`
Grouped report: `Docs/researches/groups/group-002895-b0cbd688993b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/mac_be.c`
- Purpose: BE-generation MAC backend implementing the `rtw89_mac_gen_def` vtable for newer Realtek chips; it provides BE-specific memory maps, init sequences, register programming, firmware-download control, DBCC/MLO support, coexistence, beamforming setup, and diagnostics.
- Important symbols/configuration:
  - Static tables: `rtw89_mac_mem_base_addrs_be`, `rtw89_port_base_be`, `rtw89_mac_mu_gid_addr_be`.
  - Capability/enable helpers: `rtw89_mac_check_mac_en_be()`, `dmac_func_en_be()`, `cmac_pwr_en_be()`, `cmac_func_en_be()`, `dbcc_enable_be()`.
  - HFC/DLE setup: `hfc_get_mix_info_be()`, `hfc_mix_cfg_be()`, `dle_mix_cfg_be()`, `wde_quota_cfg_be()`, `ple_quota_cfg_be()`, `dle_quota_change_be()`, `dle_buf_req_be()`, `set_cpuio_be()`.
  - Bring-up sequence: `sys_init_be()`, `trx_init_be()`, then nested `dmac_init_be()` and `cmac_init_be()` stages.
  - CMAC/DMAC sub-init blocks: scheduler, address CAM, RX filter, NAV, TRX protocol, RMAC/TMAC, response packet control, DMA routing, MLO init.
  - Power/firmware control: `rtw89_mac_reset_pwr_state_be()`, `rtw89_mac_disable_cpu_be()`, `rtw89_mac_fwdl_enable_wcpu_be()`, `fwdl_get_status_be()`, `rtw89_fwdl_check_path_ready_be()`.
  - XTAL serial interface access: `rtw89_mac_write_xtal_si_be()`, `rtw89_mac_read_xtal_si_be()`.
  - PHY/report/coex hooks: `rtw89_mac_cfg_phy_rpt_be()`, `rtw89_mac_set_edcca_mode_be()`, `rtw89_mac_cfg_ppdu_status_be()`, `rtw89_mac_cfg_gnt_v2/v3()`, `rtw89_mac_cfg_ctrl_path_v2()`, `rtw89_mac_cfg_plt_be()`.
  - Beamforming: `rtw89_mac_bf_assoc_be()`, `rtw89_mac_init_bfee_be()`, CSI parameter/RRSC programming.
  - Diagnostics: `rtw89_mac_dump_qta_lost_be()`, `rtw89_mac_dump_err_status_be()`, `mac_is_txq_empty_be()`.
  - Exported backend object: `const struct rtw89_mac_gen_def rtw89_mac_gen_be`.
- Dependencies:
  - Includes `debug.h`, `efuse.h`, `fw.h`, `mac.h`, `reg.h`.
  - Depends on register definitions/macros for BE chips, chip IDs `RTL8922A`/`RTL8922D`, HCI type, firmware helpers, DLE/HFC structs from `mac.h`, and poll helpers like `read_poll_timeout`.
- Integration role:
  - This file is the BE implementation that `chip->mac_def` points to; all generic wrappers in `mac.h` dispatch here for BE hardware.
  - It bridges generic driver flows to exact BE register programming and silicon-revision quirks.
  - It also defines exported helpers reused elsewhere, such as `rtw89_mac_cfg_gnt_v2/v3()`, `rtw89_mac_stop_sch_tx_v2()`, and `rtw89_mac_cfg_phy_rpt_be()`.
- Risks:
  - Initialization order is strict; many stages assume prior DMAC/CMAC/DLE state and poll for hardware readiness.
  - Extensive chip-specific branching (`RTL8922A` vs `RTL8922D`, PCIe vs USB/SDIO) increases maintenance risk.
  - DBCC band1 enable/disable changes quotas, CMAC power, BB reset, and firmware notification; partial failure can leave split state.
  - Several routines directly manipulate low-level power and CPU boot registers; timeout handling is present but recovery paths are limited.
  - `rtw89_wow_config_mac_be()` writes `R_BE_RX_FLTR_OPT` back using `rtw89_write32_set(..., R_BE_RX_FLTR_OPT)`, which is visually suspicious because the value being set is also the register macro.
- Study notes:
  - Best entry path is `trx_init_be()`; it shows the full BE MAC bring-up sequence.
  - Then inspect `cmac_init_be()` and `dmac_init_be()` for functional partitioning.
  - Use the final `rtw89_mac_gen_be` initializer as the map from generic hooks in `mac.h` to BE implementations.
