# Research: sources/gcc/gcc/cobol/genmath.h

## Purpose
`genmath.h` is a narrow interface header for arithmetic-exception support within the COBOL generator. It exposes two setup helpers that initialize label-associated bookkeeping used by arithmetic and compute operations before control-flow lowering emits ON SIZE ERROR or compute-error handling paths.

## Important APIs/Data Structures
- `set_up_on_exception_label(cbl_label_t *arithmetic_label)` prepares the `arith_error` structure associated with a label.
- `set_up_compute_error_label(cbl_label_t *compute_label)` prepares the `compute_error` structure and its integer status slot.
- No new structs are defined here; the API relies on fields embedded in `cbl_label_t` and the opaque support structs `cbl_arith_error_t` and `cbl_compute_error_t` from other headers.

## Control Flow
The header implies a simple usage pattern: higher-level arithmetic generators call one or both setup helpers before emitting arithmetic work and subsequent conditional branches. The setup is idempotent by design in the implementation, so callers can invoke it defensively when optional labels are present.

## Dependencies
- Depends on `cbl_label_t` and associated embedded support structs defined elsewhere in the COBOL front end.
- Serves `genmath.cc` and any other arithmetic-related generator code needing to prepare exception bookkeeping.

## Integration Points
- `parser_add`, `parser_subtract`, `parser_multiply`, `parser_divide`, and `parser_op` in `genmath.cc` are the obvious consumers.
- The functions sit between generic statement expansion and lower-level control-flow helpers in `gengen.*`, because arithmetic labels ultimately become generated goto/label pairs and compute-error storage.

## Risks
- The API is tiny but tightly coupled to the internal layout of `cbl_label_t`. Any structural change there requires synchronized updates.
- Because the header provides only setup primitives, callers still need to sequence them correctly with actual arithmetic generation and error-branch emission.

## Test/Build Signals
- There is no executable logic in this header, so direct test signals are absent.
- Build value comes from declaration consistency with `genmath.cc` and successful visibility of the dependent label types.
- Since these helpers support exception-path generation, downstream tests should exercise both labels-present and labels-absent arithmetic cases.
