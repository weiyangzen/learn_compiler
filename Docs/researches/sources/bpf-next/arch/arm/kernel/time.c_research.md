# Research: sources/bpf-next/arch/arm/kernel/time.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/kernel/time.c`
Provides ARM arch glue for persistent clock registration, `profile_pc()` on SMP, and generic time initialization fallback. Key symbols are exported `rtc_lock` under legacy RTC/NVRAM configs, `profile_pc()`, `register_persistent_clock()`, `read_persistent_clock64()`, and `time_init()` which defers to `machine_desc->init_time` or `of_clk_init()+timer_probe()+tick_setup_hrtimer_broadcast()`. Integration role is small but central boot plumbing; risks are mostly registration-order sensitive behavior (`register_persistent_clock()` only accepts the first provider).
