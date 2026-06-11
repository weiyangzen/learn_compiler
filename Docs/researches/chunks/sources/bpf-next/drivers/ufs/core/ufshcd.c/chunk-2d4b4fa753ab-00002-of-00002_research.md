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
