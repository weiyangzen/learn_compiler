# Research: sources/binutils-gdb/gdb/mi/mi-out.h

Source group: `group-000330-12dbb28d654a`
Grouped report: `Docs/researches/groups/group-000330-12dbb28d654a_research.md`

## `sources/binutils-gdb/gdb/mi/mi-out.h`
- Purpose: class/interface definition for the MI `ui_out` implementation.
- Important symbols/config: `mi_ui_out` overrides the `ui_out` virtual surface, reports `do_is_mi_like_p() == true`, disables style escapes, tracks progress state, and computes MI-version-specific compatibility flags via `make_flags`.
- Dependencies: `ui-out.h`, `vector`, `ui_file`, `string_file`.
- Integration role: this is the ABI boundary between generic structured output producers and MI serialization.
- Risks: version-driven flags encode protocol compatibility behavior; changing `make_flags` or override coverage affects emitted breakpoint syntax and other MI consumers.
- Study notes: compare to `mi-out.c` for actual serialization; the header clearly shows which `ui_out` features MI intentionally supports or ignores.
