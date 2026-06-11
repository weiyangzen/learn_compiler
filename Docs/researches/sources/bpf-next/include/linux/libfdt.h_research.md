# Research: sources/bpf-next/include/linux/libfdt.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/libfdt.h`
Kernel wrapper that exposes the bundled device-tree compiler `libfdt` API through kernel-local environment definitions. It just includes `linux/libfdt_env.h` and then `scripts/dtc/libfdt/libfdt.h`.

Its integration role is to let in-kernel code reuse libfdt with kernel endian/types. Real semantics live in upstream `libfdt.h`, not here.
