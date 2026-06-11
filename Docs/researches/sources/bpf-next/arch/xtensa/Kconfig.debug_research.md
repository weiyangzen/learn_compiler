# Research: sources/bpf-next/arch/xtensa/Kconfig.debug

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/Kconfig.debug`
Purpose: Xtensa-specific debug and toolchain knobs.
Key pieces: TLB sanity checking, linker relaxation disable (`LD_NO_RELAX`), S32C1I boot self-test, stack-depth print length, and user-code dump on unhandled exceptions.
Integration/risk/study: `LD_NO_RELAX` materially affects code generation/link layout; `S32C1I_SELFTEST` is hardware-validation oriented, not just software debugging.
