# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_devlink.c

Source group: `group-002413-745d889e93ca`
Grouped report: `Docs/researches/groups/group-002413-745d889e93ca_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_devlink.c`
- Purpose: implements BNXT devlink support: flash update, reload/reinit, firmware activation, firmware health reporters, dump/export, selftests, devlink info/version reporting, NVM-backed devlink params, and optional remote-reset control.
- Important symbols/configuration: firmware health path (`__bnxt_fw_recover`, `bnxt_fw_diagnose`, `bnxt_fw_dump`, `bnxt_fw_recover`, reporter create/destroy/status helpers); reload path (`bnxt_dl_reload_down/up`) covering `DRIVER_REINIT` and `FW_ACTIVATE`; livepatch handling (`bnxt_dl_livepatch_activate`, `bnxt_dl_livepatch_info_put`); NVM param plumbing (`nvm_params[]`, `bnxt_hwrm_nvm_req`, param get/set/validate); info reporting (`bnxt_dl_info_get`, `bnxt_hwrm_get_nvm_cfg_ver`); registration (`bnxt_dl_register`, `bnxt_dl_unregister`).
- Dependencies: deep integration with devlink core, netdevice locking, BNXT HWRM helpers, NVM helpers, coredump routines, PTP/VF-representor helpers, and firmware capability bits from `struct bnxt`. Behavior is heavily gated by PF/VF role, HWRM spec version, chip generation, and `fw_cap` flags.
- Integration role: this is the management/control-plane face of the driver. It exposes firmware state and persistent configuration to userspace, ties devlink health to internal `bnxt_fw_health`, and coordinates destructive operations like reset/reload with NIC open/close and SR-IOV state.
- Risks: locking/state sequencing is complex. Reload paths mix `rtnl_lock`, `netdev_lock`, NIC close/open, VF rep teardown, ULP stop/start, and asynchronous FW activation wait loops. Misordered state-bit handling could wedge recovery. NVM parameter access depends on exact bit-width/dimensions and special inversions like `GRE_VER_CHECK`.
- Study notes: three high-value traces are `bnxt_dl_register()` for object model, `bnxt_dl_reload_down/up()` for lifecycle control, and `bnxt_fw_diagnose()` for how firmware health status is converted into devlink-visible severity/remedy.
