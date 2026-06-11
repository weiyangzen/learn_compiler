# Research: sources/binutils-gdb/gold/attributes.cc

Source group: `group-000430-0f0e2c618fd7`
Grouped report: `Docs/researches/groups/group-000430-0f0e2c618fd7_research.md`

## `sources/binutils-gdb/gold/attributes.cc`
- Purpose: implements parsing, merging, sizing, and serialization of ELF object attribute sections for `gold`, including per-vendor attribute blocks and final output emission.
- Important symbols:
  - `Object_attribute::size`, `is_default_attribute`, `write`: encode attributes as ULEB128 tag/value pairs plus optional NUL-terminated strings; default-valued attributes are omitted unless the type disallows defaults.
  - `Vendor_object_attributes::{size,new_attribute,get_attribute,write}`: manage known tags in a fixed array and unknown tags in a map, and emit one vendor subsection with vendor name, `Tag_File`, and attribute payload.
  - `Attributes_section_data::{Attributes_section_data,merge,write,size}`: parse raw section bytes beginning with `'A'`, keep per-vendor state, merge only target-independent compatibility metadata, and re-emit the section.
  - `Output_attributes_section_data::do_write`: marshals in-memory attributes into the output file view.
- Dependencies/configuration:
  - Uses `parameters->target()` hooks for vendor name, tag reorder (`attributes_order`), vendor-specific argument typing, and target standard vendor string.
  - Uses `int_encoding.h` ULEB128 helpers and `elfcpp`/vector insertion helpers for fixed-width integer encoding.
- Integration role: this is the linker-side representation of `.attributes`-style metadata. It both consumes input object attributes and synthesizes the output section written by `Output_section_data`.
- Risks:
  - `Object_attribute::matches` appears logically wrong: it returns true when integer values differ but string values match, despite the comment saying both values must match. If used, it would invert integer equality semantics.
  - Parsing trusts embedded C strings via `strlen` without explicit subsection-bound checks before every read; malformed inputs could rely on outer size clipping only.
  - `Vendor_object_attributes::new_attribute` asserts that unknown tags are inserted only once; duplicate tags in one vendor subsection would trip assertions in checked builds.
- Study notes: track the two vendor namespaces only: processor-specific (`OBJ_ATTR_PROC`) and `"gnu"` (`OBJ_ATTR_GNU`). The parser ignores `Tag_Section`/`Tag_Symbol` payloads entirely; only file-scope attributes are retained.
