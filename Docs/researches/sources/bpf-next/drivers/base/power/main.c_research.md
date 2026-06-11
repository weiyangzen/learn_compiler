# Research: sources/bpf-next/drivers/base/power/main.c

Source group: `group-001055-e201dd0a96c3`
Grouped report: `Docs/researches/groups/group-001055-e201dd0a96c3_research.md`

## `sources/bpf-next/drivers/base/power/main.c`
- Purpose: core device power-management orchestrator for system sleep/hibernate transitions. It owns device ordering, async execution, callback dispatch, watchdogs, and transitions across prepare/suspend/late/noirq/resume/complete phases.
- Important symbols/config: global lists `dpm_list`, `dpm_prepared_list`, `dpm_suspended_list`, `dpm_late_early_list`, `dpm_noirq_list`; `device_pm_add()/remove()`, `dpm_prepare()`, `dpm_suspend*()`, `dpm_resume*()`, `dpm_complete()`, `device_pm_check_callbacks()`, `dev_pm_skip_suspend()/resume()`. Extensive config gating around sleep, hibernate callbacks, async, watchdog, cpufreq/devfreq/thermal.
- Dependencies/integration: drives callbacks from PM domains, device type/class/bus, and driver PM ops; coordinates with runtime PM, device links, wake IRQ handling, suspend tracing, async framework, and probe blocking.
- Risks: this is highly stateful code. Ordering depends on parent/child and supplier/consumer relationships, not just tree ancestry. Flags like `direct_complete`, `smart_suspend`, `must_resume`, and `work_in_progress` are subtle. Error rollback differs by phase and can resume partial state. Async paths rely on completions and careful refcounting to survive device deletion during callbacks.
- Study notes: read phase-by-phase rather than top-to-bottom. First understand list transitions, then per-device callback selection, then async dependency waiting, then optimization flags (`direct_complete`, `smart_suspend`).
