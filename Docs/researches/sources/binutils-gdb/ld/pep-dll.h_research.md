# Research: sources/binutils-gdb/ld/pep-dll.h

Source group: `group-000497-34f62d73d7ac`
Grouped report: `Docs/researches/groups/group-000497-34f62d73d7ac_research.md`

## `sources/binutils-gdb/ld/pep-dll.h`
PE+ namespaced public header matching `pe-dll.h`. It exposes the same API shape and configuration knobs, but under `pep_*` symbols.

Important items:
- Global flags such as `pep_dll_export_everything`, `pep_dll_compat_implib`, `pep_use_coff_long_section_names`, `pep_dll_enable_reloc_section`.
- `exclude_type` enum is repeated here for PE+ callers.
- Public APIs for target setup, DEF/implib processing, import fixups, DLL probing, and section build/fill phases.

Dependencies and integration are the PE+ analogue of `pe-dll.h`; callers can use the same conceptual workflow without colliding with 32-bit PE symbols.

Risks: duplicated API surface must stay synchronized with `pe-dll.h` and the macro-renamed implementation in `pep-dll.c`.

Study notes: use alongside `pep-dll.c` to track which PE+ entry points are surfaced to emulation code.
