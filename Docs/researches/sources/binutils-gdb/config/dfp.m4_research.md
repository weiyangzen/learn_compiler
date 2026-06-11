# Research: sources/binutils-gdb/config/dfp.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/dfp.m4`
Purpose: enable decimal floating-point extension selection based on target and user option.

Important symbols/configuration: `GCC_AC_ENABLE_DECIMAL_FLOAT`, `--enable-decimal-float={no,yes,bid,dpd}`, outputs `enable_decimal_float` and `default_decimal_float`. Dependencies: target triplet matching; no compile probe. Integration role: compile-time policy switch for decimal-float support and format choice. Risks/study notes: x86/aarch64 default to `bid`, others to `dpd`; even when disabled, `default_decimal_float=dpd` is retained for dependency reasons.
