# Research: sources/bpf-next/drivers/devfreq/devfreq-event.c

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/devfreq-event.c`
- Core `devfreq-event` framework: registers `struct devfreq_event_dev` objects in a global class/list, exposes enable/disable/set/get/reset helpers, and resolves providers from DT phandles via `devfreq_event_get_edev_by_phandle()` / `_count()`.
- Important symbols: `devfreq_event_enable_edev()` / `disable_edev()` maintain `enable_count` under `edev->lock`; `devfreq_event_add_edev()` validates mandatory ops (`set_event`, `get_event`), registers a class device named `eventN`, and publishes read-only sysfs attrs `name` and `enable_count`; managed wrappers use devres.
- Integration/risk notes: consumers must balance enable/disable and only call event ops while enabled; lookup falls back from parent OF node match to `desc->name`, so naming consistency matters; teardown warns on nonzero `enable_count` but still unregisters, so misuse can hide lifetime bugs.
