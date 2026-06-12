# Research: sources/gcc/gcc/rtl-error.cc

## Purpose
`rtl-error.cc` provides RTL-specific diagnostics, mainly for inline asm-backed RTL and fatal instruction-consistency failures. It translates low-level RTL context into source-aware diagnostics and unified abort behavior.

## Important APIs/Data Structures
- `location_for_asm(const rtx_insn *insn)`: extracts the best source location from an `ASM_OPERANDS`-containing instruction.
- `diagnostic_for_asm(const rtx_insn *, const char *, va_list *, diagnostics::kind)`: shared formatter/emitter for asm diagnostics.
- `error_for_asm(const rtx_insn *, const char *, ...)`: emits an error at the asm's source location.
- `warning_for_asm(const rtx_insn *, const char *, ...)`: emits a warning at the asm's source location.
- `_fatal_insn(const char *msgid, const_rtx insn, const char *file, int line, const char *function)`: prints a translated fatal message, dumps the RTL, and aborts.
- `_fatal_insn_not_found(const_rtx insn, ...)`: chooses between "unrecognizable insn" and "constraint failure" fatal messages based on `INSN_CODE`.
- Uses `diagnostics::diagnostic_info`, `rich_location`, and the global diagnostic context `global_dc`.

## Control Flow
For asm diagnostics, callers enter through `error_for_asm` or `warning_for_asm`. These wrap varargs handling and delegate to `diagnostic_for_asm`, which constructs a `rich_location` using `location_for_asm`, fills a `diagnostic_info`, and reports it through GCC's diagnostic subsystem.

`location_for_asm` inspects the instruction pattern and recognizes several common forms:
- direct `ASM_OPERANDS`
- `SET` with `ASM_OPERANDS` source
- `PARALLEL` whose first element is either of the above
If no asm operand can be found, it falls back to `input_location`.

Fatal paths enter through `_fatal_insn` or `_fatal_insn_not_found`. `_fatal_insn` emits a translated error message, manually decrements `errorcount` so the fatal path does not distort normal error accounting, dumps the RTL with `debug_rtx`, and terminates via `fancy_abort`. `_fatal_insn_not_found` selects the specific fatal text based on whether the instruction was recognized.

## Dependencies
- Includes GCC diagnostic infrastructure via `diagnostic.h`, `diagnostic-core.h`, and `intl.h`.
- Requires RTL definitions from `rtl.h` and target machine basics from `tm.h`.
- Depends on `ASM_OPERANDS_SOURCE_LOCATION`, `PATTERN`, `GET_CODE`, and other RTL accessors.

## Integration Points
- Used by backend code that wants source-located diagnostics for inline asm after translation to RTL.
- The fatal helpers are part of GCC's long-standing RTL invariant-checking path and are likely referenced through macros in other headers or backend code.
- Bridges low-level RTL patterns to high-level source diagnostics without requiring the caller to decode pattern variants.

## Risks
- `location_for_asm` only understands a limited set of pattern shapes; unusual asm encodings will degrade to `input_location`.
- `_fatal_insn` always aborts after dumping RTL, so accidental invocation is catastrophic but intentional.
- Manual `errorcount--` maintenance assumes GCC's diagnostic accounting behavior remains stable.

## Test/Build Signals
- Build integration is straightforward: this is a small utility translation unit with no pass registration.
- The strongest runtime signal is `fancy_abort` on inconsistent RTL, which makes failures explicit.
- Diagnostic quality can be inferred from source locations attached to `error_for_asm` and `warning_for_asm`.
