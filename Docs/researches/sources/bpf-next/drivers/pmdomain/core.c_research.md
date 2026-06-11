# Research: sources/bpf-next/drivers/pmdomain/core.c

Source group: `group-003095-1a12753607f5`
Grouped report: `Docs/researches/groups/group-003095-1a12753607f5_research.md`

## `sources/bpf-next/drivers/pmdomain/core.c`
- **Purpose:** Core generic PM domain (`genpd`) framework. It owns domain lifecycle, per-device attachment, parent/subdomain hierarchy, runtime/system suspend flows, DT provider plumbing, performance-state propagation, and debugfs accounting.
- **Important symbols/configuration:** `genpd_lock_ops` selects mutex/spin/raw-spin locking by flags (`GENPD_FLAG_IRQ_SAFE`, `GENPD_FLAG_CPU_DOMAIN`); `pm_genpd_init()`, `pm_genpd_remove()`, `pm_genpd_add_device()`, `pm_genpd_add_subdomain()` are the main constructors; exported consumer APIs include `dev_pm_genpd_set_performance_state()`, `dev_pm_genpd_set_next_wakeup()`, `dev_pm_genpd_set_hwmode()`, `dev_pm_genpd_rpm_always_on()`, `dev_pm_genpd_suspend()/resume()`. `CONFIG_PM_SLEEP`, `CONFIG_PM_GENERIC_DOMAINS_OF`, and `CONFIG_DEBUG_FS` gate major feature blocks.
- **Dependencies:** Heavy use of runtime PM, PM QoS, OPP, notifier chains, OF/fwnode plumbing, workqueues, debugfs, and CPU helpers. `governor.c` supplies `dev_power_governor` callbacks through `genpd->gov`; provider drivers in `imx/*` register domains through the OF helper APIs here.
- **Integration role:** This is the ABI surface for provider drivers and consumers. Provider code fills `struct generic_pm_domain` callbacks/flags and registers via `pm_genpd_init()` plus `of_genpd_add_provider_*()`. Consumer devices attach through DT parsing (`genpd_dev_pm_attach*()`), then domain callbacks become the device’s `pm_domain` ops.
- **Risks:** Concurrency is central: lock nesting across parent/child domains, `sd_count` bookkeeping, and notifier-driven state changes are easy failure points. Power-state rollback paths (`_genpd_set_performance_state()` and parent rollback) are non-trivial. Some paths intentionally tolerate stale wakeup/performance data, so ordering bugs can become silent power regressions rather than hard failures.
- **Study notes:** Read in layers: `pm_genpd_init()` setup, then runtime path (`genpd_runtime_suspend/resume()`), then hierarchy path (`genpd_power_on/off()`), then DT/provider helpers. Debugfs functions are useful for understanding observable state and residency accounting.
