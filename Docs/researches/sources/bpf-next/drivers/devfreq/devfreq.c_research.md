# Research: sources/bpf-next/drivers/devfreq/devfreq.c

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/devfreq.c`
- Main devfreq core: owns governor/device registries, OPP/QoS-constrained frequency selection, monitoring workqueue, suspend/resume paths, sysfs/debugfs surfaces, transition notifier chains, and helper APIs (`devfreq_add_device()`, `devfreq_recommended_opp()`, notifier registration).
- Important mechanics: `devfreq_get_freq_range()` merges freq-table bounds, PM QoS, and OPP scaling limits; `devfreq_set_target()` emits PRE/POST transition notifications and tracepoints, updates stats, and tracks `previous_freq`/`resume_freq`; monitor helpers schedule delayed or deferrable work unless governor is `IRQ_DRIVEN`.
- Integration/risk notes: most core paths require `devfreq->lock` or `devfreq_list_lock`; governor switching and sysfs writes are serialized globally; error unwinding in `devfreq_add_device()` relies on `devfreq_remove_device()`/release callbacks, so partially initialized QoS/notifier state is a key review area; user-visible ABI includes sysfs attrs like `governor`, `min_freq`, `max_freq`, `trans_stat`, `polling_interval`, `timer`, plus debugfs `devfreq_summary`.
