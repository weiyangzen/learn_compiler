# Research: sources/bpf-next/arch/x86/boot/compressed/tdx-shared.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/tdx-shared.c`
Thin translation unit that includes shared TDX logic with `error.h` in scope. It exists to compile the common TDX support into the compressed boot image; study emphasis is on inclusion-based code sharing across boot stages.
