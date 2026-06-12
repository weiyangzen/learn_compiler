# Research: sources/gcc/gcc/rtl-error.h

## Purpose
`rtl-error.h` declares RTL-specific diagnostic entry points for source-located asm warnings/errors. It is the small public interface for the utility code implemented in `rtl-error.cc`.

## Important APIs/Data Structures
- `error_for_asm(const rtx_insn *, const char *, ...)`
- `warning_for_asm(const rtx_insn *, const char *, ...)`
- Both declarations carry `ATTRIBUTE_GCC_DIAG(2,3)`, enabling format-string checking in GCC's diagnostic style.
- Includes `rtl.h` for `rtx_insn` and `diagnostic-core.h` for diagnostic attributes/core types.

## Control Flow
This header only declares functions. Callers supply an RTL instruction plus a diagnostic format string and arguments; the implementation in `rtl-error.cc` maps that instruction back to an asm source location and emits the requested diagnostic kind.

The format-checking attribute is part of the intended control discipline: misuse should be caught at compile time in GCC itself.

## Dependencies
- Directly depends on the RTL type system and diagnostic core headers.
- Implemented by `rtl-error.cc`.
- Intended for backend and RTL-expansion code that needs to report errors on inline asm operands.

## Integration Points
- Forms the public include-side contract for asm-oriented RTL diagnostics.
- Lets backend code avoid reaching into the general diagnostics subsystem directly for the common "report this against the asm statement" case.

## Risks
- The interface is narrow; it does not expose the fatal-insn helpers from `rtl-error.cc`, so callers needing abort semantics use other headers/macros.
- As with any varargs diagnostic API, caller correctness depends on the format string matching the argument list, though the GCC attribute reduces that risk.

## Test/Build Signals
- Header guard and GCC diagnostic attributes are the main build signals.
- Correct integration is usually observed indirectly through compile-time format checking and source-located asm diagnostics at runtime.
