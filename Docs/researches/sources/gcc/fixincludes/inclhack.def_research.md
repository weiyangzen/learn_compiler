# Research: sources/gcc/fixincludes/inclhack.def

## Purpose
`inclhack.def` is the authoritative declarative database of header fixes known to GCC `fixincludes`. It describes which headers are targeted, how to recognize broken patterns, which machines a fix applies to, and whether the repair is a format replacement, sed script, wrapper insertion, shell fragment, or compiled subroutine.

## Important APIs/Data Structures
- Top-level `fix = { ... };` records, each with fields such as:
  `hackname`
  `files`
  `mach`
  `not_machine`
  `select`
  `bypass`
  `replace`
  `c_fix`
  `c_fix_arg`
  `sed`
  `test_text`
- Special global definitions:
  `FIXINC_DEBUG`
  AutoGen metadata and block-sorting comments.
- Encodes the source rules behind many listed fixtures, including:
  `darwin_availabilityinternal`
  `darwin_gcc4_breakage`
  `x11_class`
  `x11_new`
  `aix_assert`
  `glibc_cxx_floatn_*`
  `huge_val*_hex`
  `next_*`
  `va_i960_macro`

## Control Flow
`inclhack.def` itself is declarative, but it drives generated control flow:
1. `genfixes` feeds it to AutoGen.
2. AutoGen emits `fixincl.x`, C fix tables, compiled patch descriptors, and test metadata.
3. `fixincl.c::run_compiles` and `fix_applies` iterate those generated records in order.
4. Test fixtures in `tests/base/...` mirror the expected transformed output encoded by `test_text` and replacement directives here.

## Dependencies
- Consumed by AutoGen, not by the runtime directly.
- Must match the assumptions baked into `fixlib.h` descriptor layouts and the generated templates used by `fixincl.x`.
- References many platform/toolchain conventions, especially header paths and target triplets.

## Integration Points
- Source of truth for `fixincl.x`.
- Defines the fix names printed by `fixincl.c` at verbose levels.
- Its `test_text` and file lists align with regression inputs and expected outputs in `tests/base/...`.

## Risks
- This is the highest policy surface in the subsystem; incorrect regexes or overbroad file patterns can mass-edit vendor headers incorrectly.
- Ordering matters because fixes are applied sequentially after generation.
- The file mixes decades of platform-specific rules, so dormant entries can be hard to validate without historical targets.

## Test/Build Signals
- Successful AutoGen regeneration of `fixincl.x` is the immediate build signal.
- The `tests/base/...` fixed headers are the clearest runtime/test artifacts derived from this file.
- Mismatches between intended `test_text` transformations and produced fixture output indicate descriptor or template regressions.
