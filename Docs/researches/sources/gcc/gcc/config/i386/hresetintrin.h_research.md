# Research: sources/gcc/gcc/config/i386/hresetintrin.h

## Purpose
This header exposes the single HRESET intrinsic wrapper used to invoke the x86 hardware history reset instruction through GCC.

## Important APIs/data structures
- `_hreset(unsigned int)`
- Guard macros: `_X86GPRINTRIN_H_INCLUDED`, `__HRESET__`, `__DISABLE_HRESET__`

## Control flow
1. Rejects direct inclusion except through `<x86gprintrin.h>`.
2. Temporarily enables `target("hreset")` when the translation unit lacks `__HRESET__`.
3. Defines `_hreset` as an always-inline wrapper over `__builtin_ia32_hreset`.
4. Restores prior target options.

## Dependencies
- Depends on GCC x86 GPR intrinsic umbrella headers and the `__builtin_ia32_hreset` backend builtin.

## Integration points
- Public intrinsic entry point for code that wants to emit HRESET without hand-written assembly.
- Must stay aligned with backend ISA enablement and builtin registration.

## Risks
- Tiny file, but feature gating and umbrella-header discipline must remain consistent with the rest of the x86 intrinsic family.
- The instruction has hardware/privilege expectations outside the header's control.

## Test/build signals
- Compile/codegen tests that include `<x86gprintrin.h>` and call `_hreset` are the main validation signal.
