# Research: sources/gcc/gcc/common/config/ia64/ia64-common.cc

## Purpose
This file defines IA-64 common target defaults for optimization tuning, a small option-validation hook, and IA-64-specific exception-unwind selection.

## Important APIs/Data Structures
The key APIs are `ia64_option_optimization_table`, `ia64_handle_option`, and `ia64_except_unwind_info`. The optimization table adjusts scheduler-region and cache-related params and may incorporate `SUBTARGET_OPTIMIZATION_OPTIONS`.

## Control Flow
`ia64_handle_option` only validates `-mtls-size=` and accepts `14`, `22`, or `64`. `ia64_except_unwind_info` first honors configured SJLJ, then returns `UI_NONE` when neither exceptions nor unwind tables are enabled, otherwise returns `UI_TARGET`. The rest of the behavior is table-driven.

## Dependencies
The file depends on IA-64 target defaults like `TARGET_CPU_DEFAULT`, GCC configure macros for SJLJ support, and common option/diagnostic infrastructure.

## Integration Points
The unwind hook and optimization defaults are exported through `targetm_common` and affect generic exception setup and default optimization parameterization.

## Risks
The no-unwind path is intentional but subtle: returning `UI_NONE` when both exception and unwind-table flags are off simplifies later code but assumes all consumers interpret that correctly. TLS-size validation also hard-codes ABI policy.

## Test/Build Signals
Signals include correct diagnostics for invalid `-mtls-size=` values, expected parameter defaults, and proper unwind-mode behavior with and without exceptions/unwind tables enabled.
