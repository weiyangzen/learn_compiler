# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-64.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-64.c`
Generated 64-bit user-level PowerPC description; `initialize_tdesc_powerpc_64` sets architecture via `bfd_scan_arch("powerpc:common64")`, then emits core and FPU features into `tdesc_powerpc_64`. Key symbols are 64-bit GPR/PC/MSR/LR/CTR typing, 32-bit `cr`/`xer`, and classic FPRs plus `fpscr`. It integrates as the baseline common64 target layout; risk centers on ABI-sensitive width choices and register numbering, since there is no OS-specific or vector state here.
