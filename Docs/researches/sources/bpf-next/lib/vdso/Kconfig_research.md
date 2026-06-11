# Research: sources/bpf-next/lib/vdso/Kconfig

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/vdso/Kconfig`
Purpose: Kconfig surface for generic vDSO support flags. It declares shared feature toggles used by architectures that opt into the generic implementation.

Important symbols/config: `HAVE_GENERIC_VDSO`, `GENERIC_GETTIMEOFDAY`, `GENERIC_VDSO_OVERFLOW_PROTECT`, and `VDSO_GETRANDOM`. These are capability/config-selection points, not user-facing logic.

Dependencies/integration: guarded by `if HAVE_GENERIC_VDSO`; architectures select these to build the matching code under `lib/vdso/`. Help text documents required fallback implementations and the overflow-protection tradeoff.

Risks/study notes: `GENERIC_VDSO_OVERFLOW_PROTECT` explicitly adds a hot-path branch for safety. This file is central for understanding why later vDSO C files compile partially or fully.
