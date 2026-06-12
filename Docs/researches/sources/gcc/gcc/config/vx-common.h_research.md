# Research: sources/gcc/gcc/config/vx-common.h

## Purpose
`vx-common.h` provides target-independent GCC configuration shared by VxWorks and VxWorks AE targets. It sets baseline spec-string placeholders, normalizes `wchar_t`/`wint_t` definitions by VxWorks version, fixes debugging and unwind format policy, and records a few common target limitations such as missing profiling and math library separation.

## Important APIs/Data Structures
- Spec-string placeholders and remapping:
  - `REAL_LIBGCC_SPEC VXWORKS_LIBGCC_SPEC`
  - `VXWORKS_ADDITIONAL_CPP_SPEC`
  - `VXWORKS_LIB_SPEC`
  - `VXWORKS_LINK_SPEC`
  - `VXWORKS_LIBGCC_SPEC`
  - `VXWORKS_STARTFILE_SPEC`
  - `VXWORKS_ENDFILE_SPEC`
  - `VXWORKS_CC1_SPEC`
- Type configuration:
  - `WCHAR_TYPE_SIZE`
  - `WCHAR_TYPE`
  - `WINT_TYPE_SIZE`
  - `WINT_TYPE`
- Debug/unwind policy:
  - `DWARF2_UNWIND_INFO`
  - `DWARF2_DEBUGGING_INFO`
  - `PREFERRED_DEBUGGING_TYPE DWARF2_DEBUG`
  - `#undef VMS_DEBUGGING_INFO`
- Misc behavior:
  - `NO_DOT_IN_LABEL` for pre-VxWorks-7 targets
  - `TARGET_HAVE_CTORS_DTORS false`
  - `VXWORKS_OVERRIDE_OPTIONS`
  - `MATH_LIBRARY ""`
  - `VXWORKS_FUNCTION_PROFILER(...)` issuing `sorry`
  - `VXWORKS_KIND_NORMAL` / `VXWORKS_KIND_AE`

## Control Flow
- This header controls behavior through preprocessor conditionals:
  - if `TARGET_VXWORKS7`, `wchar_t` becomes a signed 32-bit type (`int` on 64-bit VxWorks, `long int` otherwise),
  - otherwise `wchar_t` stays `short unsigned int`,
  - if `ARM_UNWIND_INFO` is enabled, `DWARF2_UNWIND_INFO` is forced to `0`; otherwise it is forced to `1`.
- `VXWORKS_FUNCTION_PROFILER` does not profile; it emits a `sorry` diagnostic if invoked.

## Dependencies
- Requires target condition macros such as `TARGET_VXWORKS7`, `TARGET_VXWORKS64`, and `ARM_UNWIND_INFO`.
- Intended to be included before CPU-specific VxWorks headers, which can override placeholder specs or refine behavior.

## Integration Points
- Serves as a common foundation for architecture-specific `vxworks.h`/`vxworksae.h` configurations.
- Aligns target type definitions with VxWorks headers so GCC-generated `wchar_t`/`wint_t` match system expectations.
- Forces DWARF2-based debugging assumptions across VxWorks variants.

## Risks
- The header explicitly exists to make later `#if` checks deterministic across inclusion order; moving definitions elsewhere can create subtle preprocessor-time mismatches.
- `wchar_t` varies by VxWorks version and word size, so stale assumptions in architecture-specific headers can cause ABI drift.
- Constructor/destructor support and profiling are intentionally constrained; users expecting more Unix-like behavior may run into unsupported paths.

## Test/Build Signals
- Preprocessor/build signal: architecture-specific VxWorks ports should compile cleanly with these defaults before overrides.
- ABI signal: `sizeof(wchar_t)` and `sizeof(wint_t)` tests should distinguish VxWorks 7 from earlier versions.
- Diagnostics signal: invoking profiling support paths should produce the documented `sorry` behavior.
- Debugging signal: emitted debug/unwind info should consistently use DWARF2 policy across supported variants.
