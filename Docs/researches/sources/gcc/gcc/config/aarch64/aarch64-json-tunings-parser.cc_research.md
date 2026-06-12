# Research: sources/gcc/gcc/config/aarch64/aarch64-json-tunings-parser.cc

## Purpose
This file implements the JSON-to-`tune_params` loader for AArch64 tuning models. It parses user-provided JSON, validates it against the embedded schema, checks GCC major-version compatibility through `metadata.gcc_version`, and then overlays parsed values onto an existing `tune_params` instance.

## Important APIs/data structures
- `aarch64_load_tuning_params_from_json(const char *, tune_params *)` is the public file-based entry point declared in the paired header.
- `aarch64_load_tuning_params_from_json_string(...)` is the internal string-based worker that drives parsing, schema validation, and population.
- `gcc_json_context`, `json::value`, `json::object`, and `json::array` from GCC’s JSON support provide diagnostics and typed traversal.
- Field parsing is mostly macro-driven: `PARSE_INTEGER_FIELD`, `PARSE_UNSIGNED_INTEGER_FIELD`, `PARSE_BOOLEAN_FIELD`, `PARSE_STRING_FIELD`, `PARSE_OBJECT`, `PARSE_ARRAY_FIELD`, and `PARSE_ENUM_FIELD`.
- `parse_object_helper` is overloaded for plain members and const-pointer members. The pointer overload copies the base object into static storage, updates it, and rebinds the pointer.
- Helpers such as `extract_string`, `extract_integer`, `extract_unsigned_integer`, `extract_boolean`, and `parse_enum_field` centralize type conversion and warning behavior.

## Control flow
- `read_file` loads the JSON source into a NUL-terminated buffer.
- `aarch64_load_tuning_params_from_json_string` parses the JSON payload first, then checks that the root is an object.
- `check_version_compatibility` reads `metadata.gcc_version` and rejects mismatched major versions; missing metadata only triggers a warning.
- The function then parses the embedded schema JSON, locates the `tune_params` object, validates the payload with `validate_and_traverse`, and finally calls the generated `parse_tunings`.
- A post-parse safety check clears `AARCH64_EXTRA_TUNE_DISPATCH_SCHED` if JSON enables dispatch scheduling but the inherited base model has no `dispatch_constraints`.
- Under `CHECKING_P`, selftests exercise integer, boolean, string, and enum parsing through the string-based helper.

## Dependencies
- GCC JSON infrastructure: `json-parsing.h`, `json-diagnostic.h`, `aarch64-json-schema.h`.
- AArch64 backend declarations: `aarch64-protos.h`, `config/arm/aarch-common-protos.h`.
- GCC diagnostics and versioning: `diagnostic-core.h`, `version.h`.
- The parser assumes the generated `parse_tunings` routines and schema string are in sync with the current `tune_params` layout.

## Integration points
- Consumes JSON emitted by the companion printer, including the `metadata.gcc_version` convention.
- Writes directly into `tune_params`, so it is part of the target-cost/tuning configuration path rather than a standalone utility.
- Uses selftest hooks, which means parser regressions can be caught by GCC checking builds.
- The dispatch-scheduling flag scrub is an explicit integration guard for `aarch64-sched-dispatch.cc`.

## Risks
- The const-pointer `parse_object_helper` uses per-type static storage and explicitly warns that multiple pointer members of the same pointee type can conflict.
- Missing pointer-backed base structures default to zero-initialized temporaries, which can silently erase intended inherited defaults if the base tuning omits the structure.
- Schema, generated parser code, and `tune_params` must evolve together; skew would show up as validation or population failures.
- Version checking only compares major GCC version, so format changes within a major release are not separately encoded here.

## Test/build signals
- Includes `selftest.h` and defines `aarch64_json_tunings_tests`, a strong signal that this file is exercised in checking builds.
- Build-time dependency on generated schema/parser support means code generation artifacts must exist and compile together.
- Diagnostic-heavy code paths (`json_warning`, `json_error`, `error_at`) indicate behavior is intended to fail visibly rather than silently on malformed input.
