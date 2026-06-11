# Research: sources/bpf-next/tools/testing/selftests/sched_ext/hotplug.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/hotplug.c`
Purpose: toggles `/sys/devices/system/cpu/cpu1/online` to validate hotplug-triggered scheduler exits and attach races. Key symbols: `is_cpu_online()`, `toggle_online_status()`, `test_hotplug()`, `test_hotplug_attach()`. Dependencies/integration: depends on helper functions from `util.[ch]`, hotplug seq helpers in `scx/common.h`, writable sysfs CPU hotplug controls, and UEI codes. Risks/study notes: highly privileged and environment-sensitive; cleanup forces CPU1 back online, but failure paths could still leave temporary host state changes.
