# Research: sources/bpf-next/samples/Makefile

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/Makefile`
Dispatch Makefile mapping `CONFIG_SAMPLE_*` and related symbols to sample subdirectories via `obj-*` and `subdir-*`. It is purely build wiring: module-oriented samples use `obj-*`, standalone userspace directories use `subdir-*`, and some always-present directories like `vfio-mdev/` are unconditional. Integration role is to connect `samples/Kconfig` decisions into Kbuild traversal. Risk is config/build mismatch if Kconfig symbols or directory names drift.
