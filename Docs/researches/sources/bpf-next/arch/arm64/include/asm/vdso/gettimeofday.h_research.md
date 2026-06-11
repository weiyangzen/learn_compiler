# Research: sources/bpf-next/arch/arm64/include/asm/vdso/gettimeofday.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/asm/vdso/gettimeofday.h`
Purpose: native arm64 vDSO time syscall fallbacks and counter access, with compat inclusion for non-`__aarch64__` builds.

Important symbols/configuration: native fallback stubs use `svc #0`; `__arch_get_hw_counter()` returns `0` only for `VDSO_CLOCKMODE_NONE` and otherwise uses `__arch_counter_get_cntvct()`. GCC+64K-page special case defines `__arch_get_vdso_u_time_data()` with `OPTIMIZER_HIDE_VAR()` to dodge bad absolute relocations.

Dependencies/integration: couples arch timer, alternatives/sysregs, vDSO clocksource enums, and generated datapage structures.

Risks/study notes: relocation/codegen quirks matter here because vDSO is a tiny ELF image with strict mapping constraints.
