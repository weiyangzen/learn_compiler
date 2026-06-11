# Research: sources/binutils-gdb/gdb/location.h

Source group: `group-000325-e4fda0afd030`
Grouped report: `Docs/researches/groups/group-000325-e4fda0afd030_research.md`

## `sources/binutils-gdb/gdb/location.h`
- Purpose: type definitions and public API for GDB location specifications.
- Important symbols:
  - Core enums/data: `offset_relative_sign`, `line_offset`, `location_spec_type`.
  - Base class: `location_spec` with cached string representation via `to_string`/`set_string`.
  - Derived spec classes: `linespec_location_spec`, `address_location_spec`, `explicit_location_spec`, `probe_location_spec`.
  - Public factories/casts: `new_*_location_spec`, `as_*_location_spec`, `new_explicit_location_spec_function`.
  - Parsing APIs: `string_to_location_spec`, `string_to_location_spec_basic`, `string_to_explicit_location_spec`.
  - Completion support: `explicit_completion_info`.
- Dependencies/integration:
  - Depends on `symtab.h` for `CORE_ADDR`, match types, and GDB smart-pointer utilities.
  - Serves as the interface consumed by CLI/breakpoint code and the implementation in `location.c`.
- Risks:
  - The API exposes several downcast helpers guarded only by runtime assertions on `type()`.
  - The cached-string API returns `nullptr` for “unspecified” strings, so callers must not assume a non-null textual form exists.
- Study notes:
  - The header establishes a small polymorphic hierarchy with cloneability, cached serialization, and explicit/basic parsing entry points.
  - `explicit_completion_info` is specifically for completer behavior, not general parsing.
