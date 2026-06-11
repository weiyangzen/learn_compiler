## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is part of a large libabigail ABIXML corpus for a suppression/diff regression test. It describes exported ABI surface from an Android common-mainline kernel build, using repeated `<abi-instr>` blocks keyed by source path, language `LANG_C89`, and `address-size='64'`.

Important visible ABI areas:

- Kernel timekeeping exports from `kernel/time/*`: `ktime_get*`, `ktime_get_real_ts64`, `ktime_get_snapshot`, `do_settimeofday64`, clocksource registration/update functions, `time64_to_tm`, `timecounter_*`, alarm timer APIs, POSIX clock registration, clockevent registration/configuration, tick broadcast controls, `sched_clock`, and CPU idle/iowait time helpers.
- SMP/module/symbol exports: `smp_call_function*`, `on_each_cpu*`, `stop_machine`, `module_put`, `try_module_get`, `find_symbol`, `find_module`, `__module_address`, `__module_text_address`, `kallsyms_lookup_name`, `kallsyms_on_each_symbol`, and symbol formatting helpers.
- Cgroup exports and variables: `cgrp_dfl_root`, multiple `*_cgrp_subsys_*_key` static keys, `cgroup_path_ns`, `task_cgroup_path`, `css_next_descendant_pre`, `cgroup_get_from_path`, `cgroup_get_from_fd`, `cgroup_rstat_updated`, `free_cgroup_ns`, `cgroup_attach_task_all`, and `cpuset_mem_spread_node`.
- Compatibility helpers: `compat_get_timeval`, `compat_put_timeval`, `compat_get_timespec`, `compat_put_timespec`, `get_compat_sigset`, and `compat_alloc_user_space`.
- Large type/layout records for kernel structs and UAPI structs, including `tm`, `timecounter`, `cyclecounter`, `rtc_device`, `rtc_class_ops`, `rtc_time`, `rtc_wkalrm`, `alarm`, `posix_clock`, `posix_clock_operations`, `__kernel_timex`, `clock_event_device`, `symsearch`, `modversion_info`, `static_key_true`, `audit_buffer`, `net_device`, `net_device_ops`, `ifreq`, neighbour-table types, and many networking/UAPI support types.

Dependencies are represented through `type-id-*` references rather than source includes. The XML relies on stable cross-reference IDs for pointer, qualified, array, function, enum, class, typedef, and union types. Several records point to original kernel headers such as `include/linux/time.h`, `include/linux/rtc.h`, `include/linux/posix-clock.h`, `include/linux/clockchips.h`, `include/linux/module.h`, `include/linux/netdevice.h`, and UAPI headers.

Integration role: this file is test input for ABI comparison. The visible data provides concrete symbol names, ELF symbol IDs, function signatures, struct sizes, member offsets, enum values, typedefs, and source locations that libabigail can diff against another XML file and apply suppression rules.

Risks and sensitivity:

- Struct layouts are ABI-sensitive: changes to size, member order, bit offsets, pointer qualification, or enum values can alter diff results.
- The file contains many generated `type-id-*` references; manual edits can easily break referential consistency.
- The chunk starts and ends mid-document, so local conclusions should be limited to visible declarations.
- Some declarations are declaration-only or partial in this chunk, especially in the large networking/audit region near the end.

Study notes: treat this as generated ABI metadata, not handwritten source. When reviewing changes, compare symbol signatures and layout records rather than formatting. Pay special attention to exported `elf-symbol-id` entries and public UAPI/kernel struct layouts because these are the likely surfaces targeted by libabigail suppression behavior.
