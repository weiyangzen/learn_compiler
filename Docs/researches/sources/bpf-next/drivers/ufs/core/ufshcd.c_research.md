# Research: sources/bpf-next/drivers/ufs/core/ufshcd.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/ufs/core/ufshcd.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/ufs/core/ufshcd.c/chunk-2d4b4fa753ab-00001-of-00002_research.md` |
| 2 | 262144-314891 | `Docs/researches/chunks/sources/bpf-next/drivers/ufs/core/ufshcd.c/chunk-2d4b4fa753ab-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-2d4b4fa753ab-00001-of-00002`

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

### Chunk 2: `chunk-2d4b4fa753ab-00002-of-00002`

## `sources/bpf-next/drivers/ufs/core/ufshcd.c`

Partial chunk covering late-core lifecycle for the generic UFS host controller driver: async device discovery, regulator/clock bring-up, runtime/system suspend-resume, shutdown/remove, HBA allocation/init, SCSI host registration, and module registration. This is the orchestration layer that sequences lower-level helpers (`ufshcd_*`, vendor ops, SCSI/PM/clk/regulator APIs) rather than implementing protocol details directly.

Important symbols and configuration:
- `ufshcd_async_scan()` finishes probe asynchronously: `ufshcd_probe_hba()`, `ufshcd_process_probe_result()`, then `ufshcd_add_lus()`, with a matching `pm_runtime_put_sync()`.
- `ufshcd_driver_template` is the SCSI host template and defines queueing, EH hooks, reserved commands, queue depth behavior, scatter-gather limits, polling, and sysfs groups.
- `ufs_hba_vps` seeds default variant parameters, including write-booster flush threshold and devfreq/ondemand knobs.
- Power-resource helpers split host-controller rails (`vdd_hba`) from device rails (`vcc`, `vccq`, `vccq2`): `ufshcd_init_*_vreg()`, `ufshcd_setup_*_vreg()`, `ufshcd_vreg_set_lpm()/hpm()`.
- Clock management centers on `ufshcd_init_clocks()` and `ufshcd_setup_clocks()`, including vendor pre/post callbacks, optional OPP control, PM QoS updates, and trace hooks.
- PM state machines are concentrated in `__ufshcd_wl_suspend()` / `__ufshcd_wl_resume()` and controller-level `ufshcd_suspend()` / `ufshcd_resume()`. They coordinate device power mode, link state (`ACTIVE`, `HIBERN8`, `OFF`), auto-BKOPS, deep sleep, clock scaling, delayed work, and vendor suspend/resume hooks.
- Init/remove path is anchored by `ufshcd_alloc_host()`, `ufshcd_add_scsi_host()`, `ufshcd_init()`, and `ufshcd_remove()`. `ufshcd_init()` sets defaults, allocates memory/queues/workqueues, requests IRQs, enables the HBA, performs link/device init, registers sysfs nodes, and schedules async scan.
- `ufshcd_check_header_layout()` uses `BUILD_BUG_ON()` to enforce byte/bitfield layout of request/UPIU headers, making this chunk ABI/binary-layout sensitive.

Dependencies and integration role:
- Heavy kernel subsystem integration: SCSI midlayer (`scsi_add_host`, `scsi_execute_cmd`, EH callbacks), runtime/system PM, regulator and clk frameworks, devfreq/OPP, blk-mq for TMF queues, workqueues, sysfs/debugfs, DMA mask selection, IRQ registration, and tracepoints.
- Variant/platform customization is funneled through `hba->vops` (`init`, `exit`, `setup_clocks`, `suspend`, `resume`, `set_dma_mask`), so this file is the generic coordinator that platform drivers plug into.
- MCQ/SDB selection happens during SCSI host bring-up; failure to initialize MCQ falls back to SDB when supported.

Risks and edge cases visible here:
- Suspend/resume is state-heavy and fragile: combinations of runtime PM, system PM, auto-BKOPS, write-booster flush, DeepSleep, Hibern8, and error recovery can easily regress.
- The code explicitly avoids a suspend-time deadlock by handling START STOP timeout in `ufshcd_eh_timed_out()` with direct link recovery; that indicates known EH/PM coupling hazards.
- Regulator/clock error unwinds are manual and order-sensitive; incorrect future edits can leak enabled resources or break sequencing.
- `ufshcd_check_header_layout()` protects hardware-visible struct packing; field or compiler-behavior changes here can silently corrupt UTP/UPIU descriptors.
- Async probe uses runtime-PM reference pinning; mismatched get/put or failures before `async_schedule()` completion would affect autosuspend behavior.

Study notes:
- Read this chunk as the “policy/control plane” for the UFS core: resource sequencing, PM transitions, and subsystem registration.
- Track state variables while studying: `curr_dev_pwr_mode`, `uic_link_state`, `is_powered`, `system_suspending`, `is_sys_suspended`, `pm_op_in_progress`, `auto_bkops_enabled`, `b_rpm_dev_flush_capable`.
- For follow-up, the most important unseen helpers are link/device transition primitives (`ufshcd_uic_hibern8_*`, `ufshcd_reset_and_restore`, `ufshcd_probe_hba`, `ufshcd_add_lus`, `ufshcd_complete_dev_init`) because this chunk mainly sequences them.
