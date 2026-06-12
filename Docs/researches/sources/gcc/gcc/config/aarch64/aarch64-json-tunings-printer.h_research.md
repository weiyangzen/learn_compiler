# Research: sources/gcc/gcc/config/aarch64/aarch64-json-tunings-printer.h

## Purpose
This header declares the public API for serializing an AArch64 `tune_params` instance to a JSON file.

## Important APIs/data structures
- `aarch64_print_tune_params(const tune_params &params, const char *filename)` is the only exported declaration.
- `aarch64-protos.h` is included to expose the `tune_params` type.

## Control flow
- The header contains no executable logic; it is a declaration-only boundary for the printer implementation.

## Dependencies
- Relies on `aarch64-protos.h`.
- Uses the standard include guard `AARCH64_JSON_TUNINGS_PRINTER_H`.

## Integration points
- Serves as the counterpart to the parser header and exposes the printer implementation to the rest of the backend or tooling.
- The declared API participates in the same JSON tuning interchange format as the parser.

## Risks
- As with the parser header, semantic correctness depends entirely on the implementation and on `tune_params` staying compatible with the generated serialization layer.
- The API writes to a file path, so callers must manage path selection and output overwrites.

## Test/build signals
- Small interface surface suggests low direct compile risk.
- Real behavioral testing comes from the `.cc` implementation and end-to-end parse/print workflows.
