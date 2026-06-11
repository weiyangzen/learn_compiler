# Research: sources/bpf-next/arch/arm/include/asm/unistd.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/unistd.h`
Purpose: ARM syscall feature-selection header layered atop generated syscall numbers. Key symbols/config: `__ARCH_WANT_*` feature macros, `__IGNORE_fadvise64_64`, EABI-specific ignores for obsolete syscalls. Dependencies/integration: drives generic syscall table/build logic and compat selection. Risks/study notes: EABI vs OABI support changes syscall surface materially.
