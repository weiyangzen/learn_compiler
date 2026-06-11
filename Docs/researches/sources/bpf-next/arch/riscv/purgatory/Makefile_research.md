# Research: sources/bpf-next/arch/riscv/purgatory/Makefile

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/riscv/purgatory/Makefile`
- Purpose: builds the standalone RISC-V `purgatory.ro` object used by kexec, plus a check-only linked image to detect unresolved symbols.
- Important symbols/config: assembles a custom object list from kernel/lib sources; strips profile/FTRACE/stack protector/CFI/PIE/SCS flags; sets `PURGATORY_CFLAGS` for `-mcmodel=medany`, freestanding, no BSS-zeroing, no stack protector, and minimal debug; builds both `purgatory.ro` (`-r`) and `purgatory.chk` (full link check).
- Dependencies: reuses source from generic lib and arch/riscv/lib; tied to `CONFIG_ARCH_SUPPORTS_KEXEC_PURGATORY` and optional KASAN gating of string routines.
- Integration/risk/study notes: this makefile is ABI/toolchain-sensitive because purgatory must run outside normal kernel runtime assumptions; the extra `purgatory.chk` target is the key safeguard against unresolved symbols hidden by relocatable linking.
