# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/main.c

Source group: `group-002917-42a1a3b34578`
Grouped report: `Docs/researches/groups/group-002917-42a1a3b34578_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/main.c`
- Purpose: core mac80211/cfg80211 driver body for TI `wlcore`; owns device lifecycle, firmware boot/recovery, IRQ handling, interface/STA state, key management, scan orchestration hooks, channel context handling, WoWLAN setup, and `ieee80211_ops` registration.
- Important symbols/configuration: `wl1271_ops` is the central mac80211 vtable; module params `debug_level`, `fwlog`, `fwlog_mem_blocks`, `bug_on_recovery`, `no_recovery` directly alter runtime behavior. Recovery state is driven by `wl->state` plus flags like `WL1271_FLAG_RECOVERY_IN_PROGRESS`, `WL1271_FLAG_INTENDED_FW_RECOVERY`, `WL1271_FLAG_IN_ELP`, `WL1271_FLAG_SUSPENDED`. Static capability tables include rates/channels for 2.4/5 GHz.
- Dependencies: heavily calls into firmware command/ACX/hw abstraction layers (`wl1271_acx_*`, `wl12xx_cmd_*`, `wlcore_hw_*`, `wlcore_raw_*`, `wlcore_scan`, `wl1271_ps_set_mode`, sysfs/debugfs/testmode helpers). Uses mac80211 iteration, workqueues, timers, runtime PM, threaded IRQs, and platform-device resources.
- Integration role: this file is the control plane glue between Linux wireless stack and chip-specific ops supplied elsewhere via `wl->ops`; bus backends only provide transport/power, while `main.c` owns higher-level policy/state transitions.
- Risks: lock/PM ordering is subtle and intentionally releases `wl->mutex` in a few recovery/stop paths; correctness depends on state flags staying coherent. Several flows special-case recovery/suspend/ROC/scan interactions, so missed flag transitions can cause stuck queues or spurious recovery. Firmware selection depends on cached VIF counts and intended recovery to switch single-role vs multi-role images.
- Study notes: trace `wlcore_probe`/`wlcore_nvs_cb` -> `wl1271_init_ieee80211` -> `wl1271_register_hw` for bring-up; `wl1271_op_add_interface`/`__wl1271_op_remove_interface` for role lifetime; `wlcore_irq_locked` + `wlcore_fw_status` for fast-path interrupt processing; `wl1271_recovery_work` for failure semantics.
