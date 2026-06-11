# Research: sources/binutils-gdb/gold/attributes.h

Source group: `group-000430-0f0e2c618fd7`
Grouped report: `Docs/researches/groups/group-000430-0f0e2c618fd7_research.md`

## `sources/binutils-gdb/gold/attributes.h`
- Purpose: declares the attribute data model used by `gold` to represent ELF object attributes and emit them as an output section.
- Important symbols:
  - `Object_attribute`: stores type flags, integer value, and string value; static helpers classify attribute layouts.
  - `Object_attribute::arg_type`: dispatches attribute argument typing to either target-specific logic or `gnu_arg_type`.
  - `Vendor_object_attributes`: owns one vendor’s known-tag array (`NUM_KNOWN_ATTRIBUTES = 71`) plus dynamically allocated unknown-tag map entries.
  - `Attributes_section_data`: top-level container over vendor attribute sets with merge/write APIs.
  - `Output_attributes_section_data`: `Output_section_data` adapter for final file emission.
- Dependencies/configuration:
  - Depends on global `parameters`, `target.h`, `output.h`, and `reduced_debug_output.h`.
  - `gnu_arg_type` encodes GNU attribute convention: odd tags are strings, even tags integers, except `Tag_compatibility`, which is both.
- Integration role: header establishes the interface between target-specific attribute rules and generic section parse/write logic.
- Risks:
  - `Object_attribute::int_value_` is stored as `int` in the class but exposed/set as `unsigned int`; mixed signedness may matter if large values are used.
  - Manual ownership in `Other_attributes` means copy/destruction correctness depends on the custom copy constructor and destructor paths.
- Study notes: `known_attributes_` is an optimization for frequent low-numbered tags; higher-numbered tags use heap allocation and ordered map storage.
