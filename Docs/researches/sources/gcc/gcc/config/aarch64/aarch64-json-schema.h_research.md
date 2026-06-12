# Research: sources/gcc/gcc/config/aarch64/aarch64-json-schema.h

## Purpose
This header embeds the raw JSON schema that defines the structure of AArch64 tuning-parameter files. It acts as the single schema source for the generator script that produces parser and printer helpers.

## Important APIs/Data Structures
The only symbol is `static const char *schema_json`, a raw string literal containing a JSON object with `metadata.gcc_version` and a large `tune_params` tree. That tree covers cost tables (`insn_extra_cost`, `addr_cost`, `regmove_cost`, `vec_costs`, `branch_costs`, `memmov_cost`), tuning scalars (`issue_rate`, reassociation widths, `sve_width`, `max_case_values`, `extra_tuning_flags`), alignment strings, enums (`autoprefetcher_model`, `ldp_policy_model`, `stp_policy_model`), and nested prefetch settings.

## Control Flow
There is no runtime behavior here beyond exposing a raw string. The effective control flow lives in the consumer script: it extracts `schema_json`, parses it as JSON, and emits C++ helpers according to the declared primitive types (`int`, `uint`, `boolean`, `string`, `enum`) and nested object shapes.

## Dependencies
This header is intentionally self-contained, but it is tightly coupled to `aarch64-generate-json-tuning-routines.py`, which expects the exact `schema_json` declaration pattern and the specific primitive type vocabulary used inside the JSON.

## Integration Points
The schema is the source of truth for `aarch64-json-tunings-parser-generated.inc` and the corresponding printer include. It mirrors many structures also present in static cost-table definitions, giving GCC a machine-readable path for tuning data in addition to hard-coded tables.

## Risks
Because the schema is stored as a plain string, syntax mistakes are easy to make and are not checked until the generator script parses it. Renaming fields here without regenerating the generated includes would desynchronize the source tree. The type vocabulary is deliberately small, so new kinds of values require generator changes too.

## Test/Build Signals
The key signal is successful regeneration of the generated include files. Schema changes should also compile cleanly after regeneration and should be validated with representative tuning JSON inputs to ensure field names and types still match the consuming C++ structures.
