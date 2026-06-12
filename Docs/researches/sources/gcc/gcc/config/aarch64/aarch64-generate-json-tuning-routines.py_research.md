# Research: sources/gcc/gcc/config/aarch64/aarch64-generate-json-tuning-routines.py

## Purpose
This maintenance script generates the AArch64 JSON tuning parser and printer include files from the schema embedded in `aarch64-json-schema.h`. Its job is to keep schema, parsing code, and serialization code synchronized without hand-editing large repetitive helper functions.

## Important APIs/Data Structures
Key functions are `extract_schema_from_header`, `get_macro`, `generate_field_code`, `generate_field_parsing`, `generate_field_serialization`, `generate_function`, `collect_all_objects_with_paths`, `get_dependency_depth`, `generate_enum_mappings`, `generate_all_functions`, `write_generated_include_file`, and `main`. The script operates on Python `dict`/`list` schema objects parsed from JSON and builds a `function_map` keyed by hierarchical object paths.

## Control Flow
`main()` resolves paths relative to `__file__`, parses `--generate-only`, and generates parser and/or printer includes. `generate_all_functions()` extracts the raw schema from the header, parses it as JSON, walks all nested objects, assigns stable function names from full paths, sorts structures by dependency depth so leaf helpers are emitted first, and finally emits a top-level `parse_tunings` or `serialize_tunings` function. Field-level codegen dispatches on primitive strings (`int`, `uint`, `boolean`, `string`, `enum`), nested objects, and arrays of objects.

## Dependencies
The script uses only the Python standard library: `json`, `re`, `os`, `argparse`, and typing helpers. It depends on the exact raw-string pattern used by `schema_json` in `aarch64-json-schema.h` and on the existence of `aarch64-tuning-enums.def` references in generated code.

## Integration Points
Its outputs are `aarch64-json-tunings-parser-generated.inc` and the corresponding printer include. The comment block states it is run automatically when the schema header changes, so it participates in the source-generation workflow for AArch64 tuning support.

## Risks
The header-schema extractor is regex-based and therefore sensitive to formatting changes around `schema_json`. Arrays of non-object primitives are explicitly unsupported. Because generated code is string-built, naming collisions or schema shapes not covered by `generate_field_code` will fail late.

## Test/Build Signals
The script prints success/failure messages for output generation. Strong validation is round-trip: regenerate both includes, compile them, and verify parser/printer behavior against representative tuning JSON files. Schema edits should be accompanied by regeneration diffs that are easy to inspect.
