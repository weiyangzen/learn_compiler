# Research: sources/bpf-next/arch/csky/include/uapi/asm/Kbuild

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/uapi/asm/Kbuild`
Exports `unistd_32.h` to userspace and marks `ucontext.h` as generic. This controls header installation rather than runtime behavior; it matters for userspace ABI packaging.
