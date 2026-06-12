# Research: sources/gcc/gcc/testsuite/gfortran.dg/c-interop/establish-c.c

## Purpose
This helper targets the gfortran `c-interop` tests, exercising establish c behavior through C descriptors, descriptor utilities, or callback paths shared with Fortran companions.

## Important APIs/data structures
Descriptor APIs used here are `CFI_index_t`, `CFI_type_t`, `CFI_type_signed_char`, `CFI_type_short`, `CFI_type_int`, `CFI_type_long`, `CFI_type_long_long`, `CFI_type_size_t`. Named data structures include `tc_info`. Primary entry points or helpers defined in the file are `test_array`, `ctest_establish`. Notable local macros/constants include `BUFSIZE`, `DIM0`, `DIM1`, `ARRAYBUFSIZE`, `MAGIC_ELEM_LEN`.

## Control flow
The file exposes `test_array` as its first concrete entry point and routes the test through a short sequence of setup, callback/descriptor work, and invariant checking. The operational core is descriptor-oriented: the code establishes or receives a descriptor, inspects rank/type/bounds metadata, performs address or section operations, and validates the result against expected layout rules. Assertions and abort-style guards are used as the terminal oracle, so any ABI, metadata, or value mismatch fails the test immediately instead of trying to recover.

## Dependencies
Header dependencies visible in the file are `stdlib.h`, `stdint.h`, `stdio.h`, `string.h`, `ISO_Fortran_binding.h`, `dump-descriptors.h`. External linkage points include `extern void ctest_establish (void)`.

## Integration points
The source participates in the gfortran DejaGnu testsuite, where a Fortran companion or driver links this object and uses its exported procedures or globals as the interoperability boundary. Its main integration contract is the `CFI_cdesc_t` descriptor shape and the associated TS 29113 / ISO Fortran binding APIs; any front-end or runtime mismatch shows up here as descriptor-field disagreement or status-code failure.

## Risks
The code assumes exact ABI and metadata behavior; there is no soft recovery path, so minor layout or calling-convention drift becomes an immediate hard failure. Descriptor-heavy code is sensitive to rank, lower-bound, extent, stride-multiplier, and type-code interpretation, especially when allocatable, pointer, assumed-rank, or character cases are involved. The file targets ABI edge cases such as vector registers, complex scalars, virtual dispatch, or template mangling, all of which are historically prone to backend- and platform-specific regressions.

## Test/build signals
Success is implicit: the file contributes no rich output and instead relies on the absence of `assert`/`abort` failures during the companion test run. Diagnostic prints are present mainly for debugging unexpected descriptor or value states, which is useful when the testsuite captures stderr/stdout on failure. Build/runtime signal quality comes from exercising `ISO_Fortran_binding.h` declarations at compile time and then validating descriptor field values and status codes at runtime.
