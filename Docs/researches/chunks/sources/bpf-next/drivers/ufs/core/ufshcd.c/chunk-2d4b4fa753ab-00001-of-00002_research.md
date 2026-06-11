## `sources/bpf-next/drivers/ufs/core/ufshcd.c`

**Purpose.** Partial view of the main UFS host controller core for Linux. It binds UFSHCI/MMIO, UniPro/UIC control, SCSI command dispatch, device-management/query flows, runtime PM, clock scaling/gating, MCQ vs single-doorbell queueing, exception/BKOPS handling, and reset/error recovery into one `struct ufs_hba`-centric state machine.

**Important symbols and configuration.**
- Module/runtime knobs: `use_mcq_mode`, `uic_cmd_timeout`, `dev_cmd_timeout`, plus many fixed timeout/retry constants such as `NOP_OUT_TIMEOUT`, `QUERY_REQ_RETRIES`, `MAX_HOST_RESET_RETRIES`.
- State/config tables: `ufshcd_state_name[]`, `ufs_pm_lvl_states[]`, `ufs_fixups[]` for vendor/model quirks.
- Core command path: `ufshcd_queuecommand()`, `ufshcd_send_command()`, `ufshcd_map_sg()`, `ufshcd_prepare_*_upiu()`, `ufshcd_transfer_rsp_status()`, `ufshcd_release_scsi_cmd()`.
- Device-management/query path: `ufshcd_exec_dev_cmd()`, `ufshcd_query_flag()`, `ufshcd_query_attr()`, `__ufshcd_query_descriptor()`, `ufshcd_read_desc_param()`, `ufshcd_read_string_desc()`, `ufshcd_exec_raw_upiu_cmd()`, `ufshcd_advanced_rpmb_req_handler()`.
- UIC/UniPro control: `ufshcd_send_uic_cmd()`, `ufshcd_uic_pwr_ctrl()`, `ufshcd_dme_set_attr()`, `ufshcd_dme_get_attr()`, `ufshcd_uic_change_pwr_mode()`, `ufshcd_uic_hibern8_enter()/exit()`.
- PM/perf control: clock scaling (`ufshcd_devfreq_*`, `ufshcd_scale_clks()`, `ufshcd_scale_gear()`), clock gating (`ufshcd_hold()`, `ufshcd_release()`, `ufshcd_gate_work()`, `ufshcd_ungate_work()`), PM QoS helpers, sysfs attributes `clkscale_enable`, `clkgate_delay_ms`, `clkgate_enable`.
- Error/reset path: `ufshcd_check_errors()`, `ufshcd_update_uic_error()`, `ufshcd_schedule_eh_work()`, `ufshcd_err_handler()`, `ufshcd_abort()`, `ufshcd_try_to_abort_task()`, `ufshcd_reset_and_restore()`, `ufshcd_host_reset_and_restore()`.
- Probe/init path visible here: `ufshcd_hba_enable()`, `ufshcd_link_startup()`, `ufshcd_device_init()`, `ufshcd_probe_hba()`, descriptor parsing, WB/temp/RTC/device-level exception probing.

**Dependencies.**
- Heavy coupling to SCSI/block internals (`scsi_cmnd`, blk-mq tags, reserved requests, TMF flows).
- Hardware interface via UFSHCI MMIO registers and UIC commands.
- Power/perf frameworks: runtime PM, devfreq/OPP, PM QoS, regulators, clocks, workqueues.
- Vendor/platform extension hooks through `ufshcd_vops_*`.
- Optional subsystems: crypto (`ufshcd-crypto.h`), BSG, RPMB, sysfs/debugfs/tracepoints, hwmon notifications.

**Integration role.**
- This file is the orchestration layer between generic kernel storage infrastructure and vendor-specific UFS host implementations.
- It exposes many `EXPORT_SYMBOL_GPL()` entry points that likely form the ABI used by platform UFS drivers and companion modules.
- MCQ support is layered beside legacy single-doorbell mode; many branches must keep both queue models coherent.

**Risks and tricky areas.**
- Concurrency is complex: multiple locks (`host_lock`, `outstanding_lock`, `uic_cmd_mutex`, `clk_scaling_lock`, `dev_cmd.lock`, `wb_mutex`) plus workqueues and IRQ/threaded IRQ paths.
- Error handling intentionally mixes sticky saved errors, live interrupt errors, PM state, and link-broken state; misreading the state machine can cause false assumptions about recovery paths.
- Power-mode, clock-scaling, and clock-gating interact tightly with runtime PM and dev commands; ordering mistakes would be easy to introduce.
- Descriptor/query logic trusts device-reported lengths in several places and relies on careful bounds checks.
- Quirk handling materially changes behavior; device/vendor bugs are first-class control flow, not edge cases.
- `ufshcd_create_device_id()` explicitly notes an ABI contract with secure world.

**Study notes.**
- Start with the lifecycle: `ufshcd_hba_enable()` -> `ufshcd_link_startup()` -> `ufshcd_device_init()` -> `ufshcd_probe_hba()` -> `ufshcd_add_lus()`.
- Then trace fast-path I/O: `ufshcd_queuecommand()` -> setup/map/send -> interrupt/poll completion -> `ufshcd_transfer_rsp_status()`.
- Separately study the three control planes: device queries, UIC power/link commands, and TMF/error recovery.
- Cross-reference required type/layout definitions in `ufshcd-priv.h`, `ufs_quirks.h`, `unipro.h`, and MCQ/crypto helpers; many key semantics are delegated there.
- This chunk ends inside probe/async-scan area, so teardown/final probe completion code is not visible here.
