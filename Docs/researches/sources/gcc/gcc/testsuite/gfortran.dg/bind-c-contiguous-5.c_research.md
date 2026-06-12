# Research: sources/gcc/gcc/testsuite/gfortran.dg/bind-c-contiguous-5.c

## Purpose
This file supports a gfortran `BIND(C)` or assumed-type/rank test by providing a C-side entry point, driver, or data contract that the Fortran test must satisfy.

## Important APIs/data structures
Descriptor APIs used here are `CFI_cdesc_t`, `CFI_VERSION`, `CFI_attribute_other`, `CFI_type_ucs4_char`, `CFI_is_contiguous`, `CFI_index_t`, `CFI_address`. Named data structures include `loc_t`. Primary entry points or helpers defined in the file are `basic_check`, `print_str`, `check_str`, `set_str`, `do_call`, `char_assumed_size_c`, `char_assumed_size_in_c`, `char_expl_size_c`, `char_expl_size_in_c`, `char_assumed_rank_c`.

## Control flow
The file exposes `basic_check` as its first concrete entry point and routes the test through a short sequence of setup, callback/descriptor work, and invariant checking. The operational core is descriptor-oriented: the code establishes or receives a descriptor, inspects rank/type/bounds metadata, performs address or section operations, and validates the result against expected layout rules. Assertions and abort-style guards are used as the terminal oracle, so any ABI, metadata, or value mismatch fails the test immediately instead of trying to recover.

## Dependencies
Header dependencies visible in the file are `ISO_Fortran_binding.h`, `stdbool.h`, `string.h`.

## Integration points
The source participates in the gfortran DejaGnu testsuite, where a Fortran companion or driver links this object and uses its exported procedures or globals as the interoperability boundary. Its main integration contract is the `CFI_cdesc_t` descriptor shape and the associated TS 29113 / ISO Fortran binding APIs; any front-end or runtime mismatch shows up here as descriptor-field disagreement or status-code failure.

## Risks
The code assumes exact ABI and metadata behavior; there is no soft recovery path, so minor layout or calling-convention drift becomes an immediate hard failure. Descriptor-heavy code is sensitive to rank, lower-bound, extent, stride-multiplier, and type-code interpretation, especially when allocatable, pointer, assumed-rank, or character cases are involved. Byte-order assumptions are explicit, so portability depends on the target matching one of the enumerated endianness branches.

## Test/build signals
Success is implicit: the file contributes no rich output and instead relies on the absence of `assert`/`abort` failures during the companion test run. Diagnostic prints are present mainly for debugging unexpected descriptor or value states, which is useful when the testsuite captures stderr/stdout on failure. Build/runtime signal quality comes from exercising `ISO_Fortran_binding.h` declarations at compile time and then validating descriptor field values and status codes at runtime.
