# Research: sources/binutils-gdb/config/cet.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/cet.m4`
Purpose: configure-time detection and option plumbing for Intel CET on target and host libraries.

Important symbols/configuration: `GCC_CET_FLAGS`, `GCC_CET_HOST_FLAGS`, `--enable-cet`, output flag variable passed by macro argument, tests `-fcf-protection`, `-mshstk`, linker `-z ibt -z shstk`, inline asm `setssbsy`/`endbr32`. Dependencies: `GCC_ENABLE`, x86 Linux triplets, assembler/compiler/linker CET support, runtime tests when not cross compiling. Integration role: central CET feature gate before CET-related bootstrap or library flags are enabled. Risks/study notes: logic is intentionally stricter for final host compiler than stage1/non-bootstrap helpers; runtime probes try to detect CET-enabled hosts and error if CET is disabled there.
