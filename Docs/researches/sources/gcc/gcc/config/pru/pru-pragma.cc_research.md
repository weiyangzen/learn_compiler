# Research: sources/gcc/gcc/config/pru/pru-pragma.cc

## Purpose
This file implements PRU target-specific pragmas, primarily `#pragma CTABLE_ENTRY`, which tells the compiler that specific constant-table base addresses may be used for PRU constant-table load/store instructions.

## Important APIs/Data Structures
- `pru_pragma_ctable_entry (cpp_reader *)`: parses and validates the pragma.
- `pru_register_pragmas ()`: registers pragma names and a PRU address space.
- Shared data structure dependency: `pru_ctable` array from `pru-protos.h`.

## Control Flow
- The pragma parser lexes a constant-table index and a base address using `pragma_lex`.
- It validates token shape, index range, duplicate definitions, 32-bit address fit, and 256-byte alignment warning conditions.
- On success it writes `base` and `valid` into `pru_ctable[i]`.
- Registration exposes both lowercase and uppercase pragma spellings and registers `__regio_symbol` as an address space.

## Dependencies
- Uses GCC C-family pragma infrastructure, diagnostics, cpplib token kinds, and PRU backend state.
- Depends on `pru_ctable` being globally available and later consulted by code generation.

## Integration Points
- Front-end target extension for PRU source code.
- Feeds constant-table knowledge into later PRU address-lowering/codegen decisions.

## Risks
- Only immediate constant addresses are supported; source code that expects symbolic addresses will fail.
- Misconfigured or conflicting `CTABLE_ENTRY` settings directly affect generated addressing sequences.
- The parser is strict about trailing tokens and range validity, so diagnostics are expected for malformed pragmas.

## Test/Build Signals
- Front-end tests for valid/invalid `#pragma CTABLE_ENTRY` inputs are the direct signal.
- Code-generation tests using PRU constant-table loads/stores should confirm the recorded base addresses are consumed correctly.
