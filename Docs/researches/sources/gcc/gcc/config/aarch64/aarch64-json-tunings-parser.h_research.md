# Research: sources/gcc/gcc/config/aarch64/aarch64-json-tunings-parser.h

## Purpose
This header exposes the public interface for loading AArch64 tuning parameters from a JSON file into a `tune_params` structure.

## Important APIs/data structures
- `aarch64_load_tuning_params_from_json(const char *data_filename, struct tune_params *tune)` is the sole declaration.
- The header includes `aarch64-protos.h` to obtain the definition of `tune_params`.

## Control flow
- The header itself has no runtime logic; it serves as the declaration boundary for the parser implementation in the corresponding `.cc` file.

## Dependencies
- Depends directly on `aarch64-protos.h` for the target tuning structure.
- Protected by the `AARCH64_JSON_TUNINGS_PARSER_H` include guard.

## Integration points
- Consumers that want runtime tuning overrides include this header and call the declared loader.
- It pairs with the printer header and source as the inverse direction of the same JSON tuning format.

## Risks
- The API mutates an existing `tune_params` object, so callers must provide a valid base model instance and understand that JSON can override only a subset of fields.
- Because the header exposes only the file-based API, any consumers that need in-memory parsing must stay internal to the implementation unit.

## Test/build signals
- Very small surface area reduces maintenance risk, but also means almost all behavioral assurance comes from the `.cc` implementation and its selftests.
- If `tune_params` changes incompatibly in `aarch64-protos.h`, this header will compile but downstream callers may need source updates.
