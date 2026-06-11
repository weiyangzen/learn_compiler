# Research: sources/binutils-gdb/gas/config/obj-elf-attr.c

Source group: `group-000173-8cda1cea4886`
Grouped report: `Docs/researches/groups/group-000173-8cda1cea4886_research.md`

## `sources/binutils-gdb/gas/config/obj-elf-attr.c`
- Purpose: parser and recorder for ELF object attribute directives, supporting both legacy v1 attributes and newer v2 subsection-based attributes when enabled.
- Important symbols/configuration: rich local variant types for parsed arguments; v1 tracking via `recorded_attribute_info_t`, `oav1_attr_record_seen`, `oav1_attr_seen`; token/argument parsing via `obj_attr_parse_arg`, `obj_attr_parse_args`, `vendor_attribute_parse_args`, `vendor_subsection_parse_args`; v2 recorders `obj_attr_v2_record`, `obj_attr_v2_subsection_record`; public handlers `obj_attr_process_attribute`, `obj_attr_process_subsection`, `obj_elf_gnu_attribute`, `obj_elf_gnu_subsection`.
- Dependencies: depends on GAS expression/string parsing, symbol lookup, and ELF backend attribute helpers such as `bfd_elf_new_obj_attr`, `bfd_elf_obj_attr_v2_init`, `bfd_obj_attr_v2_find_by_tag`, backend subsection metadata queries.
- Integration role: converts textual `.gnu_attribute` and `.gnu_subsection` directives into backend-owned attribute structures stored on `stdoutput`.
- Risks/study notes: this parser is strict and type-driven. Identifier resolution has multiple paths: built-in keywords, backend-known tags, then assembler symbol table. v2 forbids attribute redefinition with differing values and requires subsection declaration before attributes. The `skip_whitespace` macro only advances one char per invocation, so callers rely on repeated use patterns rather than a full loop.
