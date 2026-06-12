# Research: sources/gcc/gcc/analyzer/write-to-const-diagnostics.cc

## Purpose
Provides two pending-diagnostic implementations for illegal writes detected by the analyzer: writes to const-qualified storage-like entities and writes to string literals. The file is diagnostic-focused rather than modeling-focused.

## Important APIs/data structures
- `class write_to_const_diagnostic`
  - stores `const region *m_reg` and `tree m_decl`
  - methods: `get_kind`, equality operator, `get_controlling_option`, `emit`, `describe_final_event`
- Factory: `make_write_to_const_diagnostic (const region *dest_reg, tree decl)`
- `class write_to_string_literal_diagnostic`
  - stores `const region *m_reg`
  - methods: `get_kind`, equality operator, `get_controlling_option`, `emit`, `describe_final_event`
- Factory: `make_write_to_string_literal_diagnostic (const region *reg)`

## Control flow
The file’s control flow is diagnostic dispatch:
1. A caller creates one of the diagnostics through a factory.
2. `emit` chooses warning wording.
   - `write_to_const_diagnostic` switches on `m_reg->get_kind()` to distinguish general const objects from functions and labels, then emits an additional `inform` pointing to the declaration site.
   - `write_to_string_literal_diagnostic` emits a fixed warning.
3. `describe_final_event` mirrors the final wording for path diagnostics.

## Dependencies
- Includes `analyzer/common.h`
- Includes `analyzer/region-model.h`
- Uses analyzer types from broader infrastructure: `pending_diagnostic_subclass`, `diagnostic_emission_context`, `evdesc::final_event`, region kinds like `RK_FUNCTION` and `RK_LABEL`

## Integration points
- Meant to be called by region/store mutation checks elsewhere in the analyzer
- Emits warnings under specific options:
  - `OPT_Wanalyzer_write_to_const`
  - `OPT_Wanalyzer_write_to_string_literal`
- Supplies both immediate warning text and checker-path final-event descriptions

## Risks
- Location detail for string literals is intentionally missing, noted in the comment, so diagnostics may be less actionable than declaration-backed const writes
- `write_to_const_diagnostic` relies on callers passing the correct `decl`; mismatches between region and declaration would confuse the emitted text
- The region kind switch handles only a few specialized cases, so more exotic const-like regions collapse to the generic “const object” wording

## Test/build signals
- Small, self-contained implementation under `#if ENABLE_ANALYZER`
- Warning strings are stable and likely covered by analyzer diagnostic tests
- Use of `auto_diagnostic_group` and `inform` indicates expected multi-line diagnostic output for const-object writes
