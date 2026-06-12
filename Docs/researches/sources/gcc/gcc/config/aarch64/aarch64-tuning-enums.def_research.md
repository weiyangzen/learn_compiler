# Research: sources/gcc/gcc/config/aarch64/aarch64-tuning-enums.def

## Purpose
This file is a small shared definition table for AArch64 tuning-related enum domains. It exists so the same string-to-enum vocabulary can be reused by both the JSON parser/printer layer and the internal tuning structures, avoiding duplicated lists for tuning modes.

## Important APIs/Data Structures
- The file is organized around optional macro expansion blocks:
  - `AARCH64_AUTOPREFETCH_MODE("AUTOPREFETCHER_OFF", AUTOPREFETCHER_OFF)`
  - `AARCH64_AUTOPREFETCH_MODE("AUTOPREFETCHER_WEAK", AUTOPREFETCHER_WEAK)`
  - `AARCH64_AUTOPREFETCH_MODE("AUTOPREFETCHER_STRONG", AUTOPREFETCHER_STRONG)`
  - `AARCH64_LDP_STP_POLICY(...)` entries for `DEFAULT`, `ALIGNED`, `ALWAYS`, and `NEVER`
- Each macro call pairs a user-facing string token with an internal enum symbol.
- The file ends by `#undef`-ing the macros, making it safer for repeated inclusion in different generation contexts.

## Control Flow
The control flow is purely preprocessor-driven:

1. A consumer defines `AARCH64_AUTOPREFETCH_MODE` and/or `AARCH64_LDP_STP_POLICY`.
2. If a macro is defined, the corresponding block emits one entry per supported enum value.
3. The file undefines the macros at the end so subsequent includes start from a clean state.

This structure lets different consumers generate enums, string tables, parsers, or printers from the same source list.

## Dependencies
- No direct includes.
- Requires consumers to define one or both generation macros before inclusion.
- Depends conceptually on matching internal enum identifiers existing elsewhere in the AArch64 tuning code.

## Integration Points
- Shared between JSON parsing/printing and tuning-structure definitions, as stated in the file comment.
- Likely participates in target tuning configuration serialization and deserialization, where strings must round-trip to internal tuning policies.
- Couples directly to the tuning parameter model by naming recognized autoprefetch strengths and load/store pair policies.

## Risks
- Because this is a shared source of truth, adding a new tuning enum value in only one consumer would break the intended contract; this file avoids that, but only if all consumers continue to use it.
- String spellings are externally visible to parser/printer code, so renaming values risks configuration incompatibility.
- The macro-optional design means a consumer can accidentally omit one of the macro definitions and silently generate only part of the intended support.

## Test/Build Signals
- Successful compilation of all consumers is a signal that the macro names and internal enum identifiers still match downstream code.
- Round-trip tests for JSON tuning configuration are the strongest functional signal because they validate both the string names and the enum mapping.
- Coverage should include all three autoprefetch settings and all four `LDP/STP` policies to catch omissions caused by future edits to this table.
