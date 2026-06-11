# Research: sources/bpf-next/tools/include/nolibc/arch-arm.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/arch-arm.h`
Purpose: ARM/Thumb syscall ABI glue and startup entrypoint for nolibc.

Important symbols/configuration: `__nolibc_syscall0..6`, Thumb-mode `r6/r7` swap macros, `__ARCH_WANT_SYS_OLD_SELECT`, `_start()` runtime stub.

Dependencies/integration: includes `compiler.h` and `crt.h`; selected via `arch.h`.

Risks/study notes: Thumb frame-pointer handling is the key complexity. Register constraints and syscall-number-in-`r7` behavior are architecture ABI-critical.
