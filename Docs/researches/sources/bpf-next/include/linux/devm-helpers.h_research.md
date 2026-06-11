# Research: sources/bpf-next/include/linux/devm-helpers.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/devm-helpers.h`
Purpose: tiny helper header for device-managed workqueue teardown. It wraps `INIT_DELAYED_WORK`/`INIT_WORK` plus `devm_add_action()` so work items are auto-cancelled on device detach.

Important symbols: `devm_delayed_work_autocancel()`, `devm_work_autocancel()`, and the cleanup callbacks `devm_delayed_work_drop()` / `devm_work_drop()`. Dependencies are `struct device`, workqueue APIs, and `devm_add_action()` from the driver core.

Integration role: lets drivers stay consistently in the devm lifetime model instead of mixing manual `cancel_*_sync()` with devm-managed IRQs/resources. Main risk is explicitly documented: devm cleanup happens after `remove()`, so dependent resources can still race if some pieces are manually torn down earlier.

Study notes: the header is mostly policy guidance; the value is in the comment explaining why mixed manual/devm unwinding can create hard-to-reproduce post-remove IRQ/work races.
