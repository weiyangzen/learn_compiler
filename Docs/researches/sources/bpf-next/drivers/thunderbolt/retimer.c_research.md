# Research: sources/bpf-next/drivers/thunderbolt/retimer.c

Source group: `group-003370-88344d7786c5`
Grouped report: `Docs/researches/groups/group-003370-88344d7786c5_research.md`

## `sources/bpf-next/drivers/thunderbolt/retimer.c`
- Purpose: manages USB4/Thunderbolt retimer discovery, lifetime, sysfs exposure, and retimer NVM read/write/authentication. It treats retimers as child `struct device`s under a `usb4_port`.
- Important symbols:
  - `TB_MAX_RETIMER_INDEX` is build-config dependent: `6` with `CONFIG_USB4_DEBUGFS_MARGINING`, otherwise `2`.
  - `tb_retimer_nvm_read()` is the public NVM read wrapper over `usb4_port_retimer_nvm_read()`.
  - `tb_retimer_scan()` performs enumeration, reads auth status immediately after `usb4_port_enumerate_retimers()`, enables inbound SBTX, determines onboard-vs-cable retimers, and optionally registers devices.
  - `tb_retimer_add()` reads sideband `USB4_SB_VENDOR_ID`/`USB4_SB_PRODUCT_ID`, sets `no_nvm_upgrade` based on onboard status and sector-size support, registers the device, initializes NVM/debugfs/runtime PM.
  - Sysfs attributes: `device`, `vendor`, `nvm_version`, `nvm_authenticate`; visibility is gated by `retimer_is_visible()` and `no_nvm_upgrade`.
- Dependencies/integration:
  - Uses sideband/NVM USB4 helpers declared in `tb.h` and sideband register IDs from `sb_regs.h`.
  - Shares domain serialization via `rt->tb->lock`; NVM callbacks use `mutex_trylock()` and return `restart_syscall()` instead of blocking.
  - Integrates with generic Thunderbolt NVM helpers: `tb_nvm_alloc`, `tb_nvm_read_version`, `tb_nvm_add_active/non_active`, `tb_nvm_validate`, `tb_nvm_write_buf`.
  - Called from switch/domain code to scan/remove retimers on hotplug, suspend/resume, and unplug paths.
- Risks:
  - `tb_retimer_nvm_authenticate_status()` takes `u32 *status` but passes `&status[i]` to the USB4 helper; this is an unusual pointer-to-pointer shape and worth checking carefully against the helper signature/caller expectations.
  - Inbound sideband state is intentionally left enabled during authenticate because the retimer becomes unreachable; error paths must unwind with `tb_retimer_unset_inbound_sbtx()`.
  - `mutex_trylock()` plus sysfs/runtime PM means userspace may see transient `-EAGAIN`/restart behavior under contention.
  - Enumeration depth differs by build config, so debug builds may exercise cable/margining-related retimer paths not present in normal builds.
- Study notes: follow the NVM flow in `nvm_authenticate_store()`; it is the main control path for `WRITE_ONLY`, `AUTHENTICATE_ONLY`, and `WRITE_AND_AUTHENTICATE`, and shows when flushing, validation, auth status clearing, and SBTX transitions happen.
