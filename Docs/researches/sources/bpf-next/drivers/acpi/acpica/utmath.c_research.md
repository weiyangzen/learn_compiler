# Research: sources/bpf-next/drivers/acpi/acpica/utmath.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utmath.c`
Purpose: ACPICA integer helper layer for 64-bit multiply, shifts, and divide, with software fallbacks for targets lacking native 64-bit math/divide support.

Important symbols/configuration: `ACPI_USE_NATIVE_MATH64` and `ACPI_USE_NATIVE_DIVIDE` switch between macro-driven emulation and direct C operators; core entry points are `acpi_ut_short_multiply`, `acpi_ut_short_shift_left/right`, `acpi_ut_short_divide`, and `acpi_ut_divide`. `uint64_overlay` splits a `u64` into `hi/lo` 32-bit halves for manual arithmetic.

Dependencies/integration: relies on ACPICA math macros such as `ACPI_MUL_64_BY_32`, `ACPI_DIV_64_BY_32`, `ACPI_SHIFT_LEFT_64_BY_32`, `ACPI_SHIFT_RIGHT_64_BY_32`, and ACPICA status/error reporting. These helpers are reused by formatting and string-to-integer conversion code elsewhere in this subset.

Risks: native shift variants do `operand << count` / `>> count` with no local masking, while fallback paths normalize `count & 63`; behavior therefore depends on build configuration for oversized shift counts. `acpi_ut_divide`’s non-native 64/64 path is specialized and subtle, especially its quotient adjustment/remainder reconstruction logic.

Study notes: divide-by-zero is checked consistently and returns `AE_AML_DIVIDE_BY_ZERO`. The file is mainly portability infrastructure for ACPICA on 16/32-bit environments.
