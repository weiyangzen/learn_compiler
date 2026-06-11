# Research: sources/bpf-next/arch/sh/include/mach-common/mach/romimage.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/mach-common/mach/romimage.h`
Default non-assembler ROM-image hook: `mmcif_update_progress(int nr)` is an empty inline. This is a weak board-agnostic interface point used by boot-image code; boards override it with their own `mach/.../romimage.h`.
