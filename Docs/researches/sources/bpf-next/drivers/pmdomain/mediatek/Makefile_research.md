# Research: sources/bpf-next/drivers/pmdomain/mediatek/Makefile

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/Makefile`
Purpose: maps Kconfig symbols to object files.

Important symbols/configuration: `mtk-mfg-pmdomain.o`, `mtk-scpsys.o`, `mtk-pm-domains.o`, `airoha-cpu-pmdomain.o`. Special-case `CFLAGS_REMOVE_airoha-cpu-pmdomain.o += $(CC_FLAGS_FTRACE)` under Thumb2+Clang.

Dependencies: compiler mode knobs `CONFIG_THUMB2_KERNEL`, `CONFIG_CC_IS_CLANG`, `CC_FLAGS_FTRACE`.

Integration role: ensures Airoha SMCCC code is built without profiling hooks that would conflict with `r7` frame-pointer use.

Risks/study notes: the Thumb2/Clang guard is ABI-sensitive and specifically tied to SMCCC calling conventions; any future profiling/instrumentation change around this file should be checked against this exception.
