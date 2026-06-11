# Research: sources/bpf-next/drivers/base/power/clock_ops.c

Source group: `group-001055-e201dd0a96c3`
Grouped report: `Docs/researches/groups/group-001055-e201dd0a96c3_research.md`

## `sources/bpf-next/drivers/base/power/clock_ops.c`
- Purpose: manages per-device clocks used by PM, including list ownership, suspend/resume sequencing, and optional notifier-based auto-setup.
- Important symbols/config: under `CONFIG_PM_CLK`, key pieces are `struct pm_clock_entry`, `pm_clk_add()/remove_clk()`, `pm_clk_create()/destroy()`, `pm_clk_suspend()/resume()`, `pm_clk_runtime_suspend()/resume()`, and `pm_clk_add_notifier()`. Without `CONFIG_PM_CLK`, the notifier degrades to brute-force enable/disable behavior.
- Dependencies/integration: depends on `pm_subsys_data` from `common.c`, generic PM callbacks, clk framework, OF clock enumeration, and bus notifiers. Locking mixes `psd->lock` and `psd->clock_mutex` to handle operations that may sleep.
- Risks: concurrency is the hard part. `clock_op_might_sleep` switches runtime behavior between spinlock-only and mutex-based paths; misuse in atomic context returns `-EPERM`. Status transitions (`ACQUIRED/PREPARED/ENABLED`) and `enabled_when_prepared` encode subtle clk-provider behavior.
- Study notes: start from the locking helpers, then the lifecycle of `pm_clock_entry`, then the suspend/resume traversal. This file is mostly about safe clock ownership under PM.
