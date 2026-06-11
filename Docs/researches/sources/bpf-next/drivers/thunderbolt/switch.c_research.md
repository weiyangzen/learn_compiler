# Research: sources/bpf-next/drivers/thunderbolt/switch.c

Source group: `group-003370-88344d7786c5`
Grouped report: `Docs/researches/groups/group-003370-88344d7786c5_research.md`

## `sources/bpf-next/drivers/thunderbolt/switch.c`
- Purpose: core router/switch implementation: NVM management, port initialization/helpers, sysfs/device model, link-width/lane-bonding control, suspend/resume/reset, DMA port handling, and switch add/remove lifecycle.
- Important symbols/configuration:
  - NVM/auth cache: `struct nvm_auth_status`, global `nvm_auth_status_cache`, and helpers `nvm_get/set/clear_auth_status()` preserve auth failure status across power cycles.
  - Switch NVM pipeline: `tb_switch_nvm_init()`, `tb_switch_nvm_add()`, `nvm_validate_and_write()`, `nvm_authenticate()`, and sysfs stores `nvm_authenticate[_on_disconnect]_store`.
  - Port primitives: `tb_port_state()`, `tb_wait_for_port()`, HopID alloc/free, link speed/width getters, lane bonding, credit refresh, USB3/PCIe/DP adapter enable helpers.
  - Switch lifecycle: `tb_switch_alloc()`, `tb_switch_configure()`, `tb_switch_add()`, `tb_switch_remove()`, `tb_switch_resume()/suspend()`, `tb_switch_reset()`.
  - Sysfs surface includes authorization, keying, link speed/lane exposure, NVM controls, vendor/device identity, UUID; `switch_attr_is_visible()` is heavily policy-driven.
- Dependencies/integration:
  - Central integration point for `tb.h` abstractions: config-space accessors, DROM, link controller (`tb_lc_*`), USB4 router ops, DMA mailbox flashing, runtime PM, device model, debugfs.
  - Exposes `tb_switch_type` and many helpers used directly by `tb.c` connection-manager logic.
  - Owns child retimer cleanup via `tb_retimer_remove_all()` during removal and unplug handling.
- Risks:
  - Many code paths depend on runtime topology state (`safe_mode`, `is_unplugged`, `generation`, USB4 vs pre-USB4); mistakes often degrade into partial enumeration or misprogrammed links rather than obvious crashes.
  - `tb_switch_add_dma_port()` mixes authentication-status recovery, power cycling, and runtime-PM root-port pinning; failure ordering is subtle.
  - Link-width transitions (`tb_switch_set_link_width`, asymmetric/symmetric helpers, lane bonding) must keep both ends consistent and tolerate unplug races.
  - Sysfs methods use `mutex_trylock()` and power-management wrappers; user-visible semantics under contention or unplug are intentionally non-blocking but easy to misuse.
- Study notes:
  - `tb_switch_add()` is the best high-level entry to read first; it sequences DMA/NVM, DROM, per-port init, quirks, link state, TMU/CLx, hotplug enable, sysfs, USB4 port children, NVM devices, PM, debugfs.
  - For bandwidth/link behavior, the key state fields in `struct tb_switch` are `link_speed`, `link_width`, `preferred_link_width`, `clx`, `tmu`, `credit_allocation`, and `rpm`.
