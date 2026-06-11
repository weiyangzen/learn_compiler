# Research: sources/bpf-next/init/Kconfig

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/init/Kconfig`
- Purpose: top-level kernel initialization/general-setup Kconfig for toolchain capability detection, core init features, compression choice, namespaces/cgroups, scheduler/accounting toggles, and many baseline kernel options.
- Important symbols/configuration: compiler/linker version symbols (`CC_IS_GCC`, `CLANG_VERSION`, `LD_IS_LLD`, `RUSTC_VERSION`), capability probes (`CC_HAS_*`, `LD_*`), boot/init options (`BLK_DEV_INITRD`, `BOOT_CONFIG`, `INITRAMFS_*`), optimization level choice, and broad subsystem toggles such as `CGROUPS`, `NAMESPACES`, `PERF_EVENTS`, `RUST`.
- Dependencies/integration: drives build-time feature gating across the tree; includes many subordinate Kconfig files via `source`.
- Risks: many symbols are derived from shell probes, so build reproducibility depends on toolchain environment. Some defaults depend on exact compiler versions; changing toolchains can silently alter config visibility or defaults.
- Study notes: for this subset, pay attention to options directly referenced by `init/Makefile` and `init/*.c` (`CONFIG_BLK_DEV_INITRD`, `CONFIG_INITRAMFS_TEST`, `CONFIG_TMPFS`, `CONFIG_ROOT_NFS`, `CONFIG_CIFS_ROOT`, etc.).
