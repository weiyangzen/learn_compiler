# Research: sources/gcc/gcc/testsuite/gfortran.dg/c-interop/contiguous-2-c.c

## Purpose
This helper targets the gfortran `c-interop` tests, exercising contiguous 2 c behavior through C descriptors, descriptor utilities, or callback paths shared with Fortran companions.

## Important APIs/data structures
Descriptor APIs used here are `CFI_cdesc_t`, `CFI_index_t`, `CFI_address`, `CFI_CDESC_T`, `CFI_type_int`, `CFI_attribute_other`, `CFI_establish`, `CFI_section`. Primary entry points or helpers defined in the file are `dump_array`, `ctest`, `ctest1`, `ctest2`. Notable local macros/constants include `dump_array`.

## Control flow
The file exposes `dump_array` as its first concrete entry point and routes the test through a short sequence of setup, callback/descriptor work, and invariant checking. The operational core is descriptor-oriented: the code establishes or receives a descriptor, inspects rank/type/bounds metadata, performs address or section operations, and validates the result against expected layout rules. Control then branches on the specific descriptor transformation being tested, with success paths updating derived descriptors and failure paths reported through status codes or immediate aborts. Assertions and abort-style guards are used as the terminal oracle, so any ABI, metadata, or value mismatch fails the test immediately instead of trying to recover.

## Dependencies
Header dependencies visible in the file are `stdlib.h`, `stdio.h`, `ISO_Fortran_binding.h`, `dump-descriptors.h`. External linkage points include `extern void ctest1 (CFI_cdesc_t *a)`, `extern void ctest2 (CFI_cdesc_t *a)`, `extern void ftest1 (CFI_cdesc_t *a, int first, int last, int step)`, `extern void ftest2 (CFI_cdesc_t *a, int first, int last, int step)`.

## Integration points
The source participates in the gfortran DejaGnu testsuite, where a Fortran companion or driver links this object and uses its exported procedures or globals as the interoperability boundary. Its main integration contract is the `CFI_cdesc_t` descriptor shape and the associated TS 29113 / ISO Fortran binding APIs; any front-end or runtime mismatch shows up here as descriptor-field disagreement or status-code failure.

## Risks
The code assumes exact ABI and metadata behavior; there is no soft recovery path, so minor layout or calling-convention drift becomes an immediate hard failure. Descriptor-heavy code is sensitive to rank, lower-bound, extent, stride-multiplier, and type-code interpretation, especially when allocatable, pointer, assumed-rank, or character cases are involved.

## Test/build signals
Success is implicit: the file contributes no rich output and instead relies on the absence of `assert`/`abort` failures during the companion test run. Diagnostic prints are present mainly for debugging unexpected descriptor or value states, which is useful when the testsuite captures stderr/stdout on failure. Build/runtime signal quality comes from exercising `ISO_Fortran_binding.h` declarations at compile time and then validating descriptor field values and status codes at runtime.
