# Research: sources/bpf-next/samples/seccomp/Makefile

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/seccomp/Makefile`
- Purpose / key symbols: builds four user-space seccomp samples (`bpf-fancy`, `dropper`, `bpf-direct`, `user-trap`), linking `bpf-fancy` from `bpf-fancy.o` and `bpf-helper.o`, with userspace include path `usr/include`.
- Dependencies / integration / risks / study notes: integrates these as user programs under the kernel build system, not as kernel modules; `bpf-helper.o` is shared infrastructure for the macro-based sample.
