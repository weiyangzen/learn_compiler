# Research: sources/bpf-next/kernel/power/power.h

Source group: `group-003924-ccb306337d43`
Grouped report: `Docs/researches/groups/group-003924-ccb306337d43_research.md`

## `sources/bpf-next/kernel/power/power.h`
- Purpose: internal header for the power-management subsystem. It defines shared structs, flags, macros, and cross-file declarations for suspend, hibernate, snapshot, swap, autosleep, wakelocks, and test support.
- Important symbols: `struct swsusp_info`, `struct snapshot_handle`, image flags `SF_*`, `power_attr`/`power_attr_ro`, `image_size`, `reserved_size`, `in_suspend`, `swsusp_resume_device`, `hib_comp_algo`, `pm_test_level`, `pm_sleep_disable_secondary_cpus()/enable_secondary_cpus()`.
- Configuration role: extensive `#ifdef` shaping. Behavior and available APIs depend on `CONFIG_HIBERNATION`, `CONFIG_SUSPEND`, `CONFIG_PM_SLEEP`, `CONFIG_PM_AUTOSLEEP`, `CONFIG_PM_WAKELOCKS`, `CONFIG_HIGHMEM`, `CONFIG_STRICT_KERNEL_RWX`, and arch hibernation header support.
- Dependencies: wraps external kernel PM/CPU/freezer/crypto types and exports internal contracts between `hibernate.c`, `snapshot.c`, `swap.c`, `suspend.c`, `main.c`, and `user.c`.
- Integration role: the ABI between power subsystem translation units. In particular, `SF_PLATFORM_MODE`, `SF_NOCOMPRESS_MODE`, `SF_CRC32_MODE`, and `SF_COMPRESSION_ALG_LZ4` are the on-disk image protocol used across save/resume.
- Risks and study notes: the comment on `SF_COMPRESSION_ALG_LZO` marks it as a dummy default bit convention rather than a real bit; many APIs devolve to stubs under disabled configs, so call sites rely on compile-time feature selection.
