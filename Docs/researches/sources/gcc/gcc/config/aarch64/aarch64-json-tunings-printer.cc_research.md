# Research: sources/gcc/gcc/config/aarch64/aarch64-json-tunings-printer.cc

## Purpose
This file implements the AArch64 tuning-to-JSON printer. It wraps generated serializers, adds top-level metadata, pretty-prints the JSON, and writes it to disk.

## Important APIs/data structures
- `aarch64_print_tune_params(const tune_params &params, const char *filename)` is the public entry point.
- Serialization macros (`SERIALIZE_INTEGER_FIELD`, `SERIALIZE_OBJECT`, `SERIALIZE_ENUM_FIELD`, etc.) define the generated include’s behavior.
- `serialize_object_helper` has pointer and non-pointer overloads so nested optional structures can be emitted generically.
- `enum_mapping` and `serialize_enum` implement enum-to-string conversion for generated serializer tables.
- `json::object`, `json::array`, and `pretty_printer` are the main output-building types.

## Control flow
- The function chooses a default output filename of `aarch64-tuning.json` if the caller passes null or an empty string.
- It constructs a root JSON object, inserts a `metadata` object containing `gcc_version`, then inserts the serialized `tune_params` object produced by `serialize_tunings`.
- The JSON is pretty-printed into a GCC `pretty_printer`.
- The function then opens the output file, emits the formatted text, and reports an error if file creation fails.

## Dependencies
- Depends on GCC pretty-print and JSON support: `pretty-print.h`, `json.h`.
- Depends on `aarch64-protos.h` and the generated include for the target-specific tuning layout.
- Reads `GCC_major_version` from `version.h`, which is consumed by the parser’s compatibility check.

## Integration points
- Inverse of `aarch64-json-tunings-parser.cc`; both share the metadata/version convention.
- Includes `aarch64-json-tunings-printer-generated.inc`, so generated serialization code is part of this translation unit’s build.
- Emits a file format that can be version-checked and reloaded into `tune_params`.

## Risks
- File I/O errors are only detected at open time here; partial write handling is minimal.
- Pointer members serialize as nested objects even when absent, because the pointer helper returns an empty object rather than omitting the field.
- Enum fallback behavior in `serialize_enum` returns the first mapping if no exact match is found, which hides invalid enum values if they ever reach the printer.

## Test/build signals
- The metadata version field is a direct compatibility signal for the parser.
- The file’s success depends on generated serializer code compiling with the current `tune_params` shape.
- No local selftests are present here; validation is mostly by successful reload/parsing and target build coverage.
