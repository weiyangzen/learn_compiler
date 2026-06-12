# Research: sources/gcc/gcc/config/aarch64/aarch64-json-tunings-parser-generated.inc

## Purpose
This auto-generated include contains the concrete parser helpers that map JSON tuning input into GCC’s AArch64 tuning structures. It is generated from `aarch64-json-schema.h` by `aarch64-generate-json-tuning-routines.py`, so its value is in the emitted routine set rather than handwritten logic.

## Important APIs/Data Structures
The file defines enum-mapping tables for `autoprefetcher_model`, `ldp_policy_model`, and `stp_policy_model`, followed by many templated `parse_*` helpers such as `parse_insn_extra_cost_alu`, `parse_vec_costs_sve`, `parse_vec_costs_issue_info`, `parse_prefetch`, and the top-level `parse_tunings`. The implementation relies on macros like `PARSE_INTEGER_FIELD`, `PARSE_UNSIGNED_INTEGER_FIELD`, `PARSE_BOOLEAN_FIELD`, `PARSE_STRING_FIELD`, `PARSE_ENUM_FIELD`, `PARSE_OBJECT`, and `PARSE_ARRAY_FIELD`.

## Control Flow
Each helper accepts a `gcc_json_context`, a `json::object`, and a target structure reference. Control flow is straightforward and schema-driven: read fields by name, recurse into nested objects, and iterate arrays of object elements with generated element parsers. `parse_tunings` is the root entry point and walks the full `tune_params` object in schema order.

## Dependencies
The file depends on the existence of the parse macros, `enum_mapping`, `gcc_json_context`, JSON object types, and concrete destination structures with field names matching the schema. It also includes enum values from `aarch64-tuning-enums.def`.

## Integration Points
This include is consumed by AArch64 tuning code that loads JSON tuning descriptions into backend data structures. It is tightly coupled to both the schema header and the generator script.

## Risks
As generated code, it is easy to treat as authoritative even though the real source of truth is the schema and generator. Manual edits would be overwritten. Schema drift, enum-table mismatch, or destination-structure field changes can all break parsing even if this file still compiles.

## Test/Build Signals
Successful compilation shows the generated signatures, macros, and field names still line up with the backend. Better signals are parser tests with valid and invalid tuning JSON, especially around enum values, nested objects, and array-shaped fields like `mult` and `fp`.
