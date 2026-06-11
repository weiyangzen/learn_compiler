# Research: sources/bpf-next/arch/sh/include/cpu-sh4/cpu/sigcontext.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/cpu-sh4/cpu/sigcontext.h`
Kernel-private SH-4 `struct sigcontext` layout for signal frames, containing GPRs, control registers, and FPU state. It mirrors the uapi definition and is layout-sensitive; any drift from user-visible `uapi/asm/sigcontext.h` would break signal delivery/restore compatibility.
