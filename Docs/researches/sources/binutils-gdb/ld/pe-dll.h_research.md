# Research: sources/binutils-gdb/ld/pe-dll.h

Source group: `group-000497-34f62d73d7ac`
Grouped report: `Docs/researches/groups/group-000497-34f62d73d7ac_research.md`

## `sources/binutils-gdb/ld/pe-dll.h`
Public header for the PE DLL helper layer. It exposes linker-global policy flags and the procedural API used by PE emulations.

Important items:
- Global mutable configuration flags for exporting, exclusions, stdcall aliasing, implib compatibility, long section names, and reloc-section emission.
- `exclude_type` enum for symbol/library/implib exclusions.
- API for target identification, DEF generation, implib generation, import-definition processing, DLL probing, section build/fill phases, auto-import scan/fixup, and long-section-name control.

Dependencies are `bfd.h`, `bfdlink.h`, and `deffile.h`; this is an ld-internal interface, not a standalone library boundary.

Integration role: binds emulation code to the PE DLL implementation in `pe-dll.c`. The API is phase-oriented: preprocess imports/exports, build synthetic sections, then fill them after layout.

Risks: almost all behavior is driven by global state rather than explicit context objects, so callers must set options in the right order and avoid cross-link contamination.

Study notes: compare this with `pep-dll.h`; the PE+ variant is mostly the same API under a different symbol namespace.
