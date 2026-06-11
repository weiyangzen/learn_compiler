# Research: sources/binutils-gdb/gas/config/obj-som.c

Source group: `group-000174-e2006f0ecffe`
Grouped report: `Docs/researches/groups/group-000174-e2006f0ecffe_research.md`

## `sources/binutils-gdb/gas/config/obj-som.c`
Implements SOM-specific pseudo-ops and stab-section setup for HP SOM targets: `.compiler`, `.version`, `.copyright`, `.weak`, and late adjustment of the special first stab entry. It depends on BFD SOM helpers (`bfd_som_attach_*`, section/subsection attribute setters), GAS frag/section APIs, and GNU stabs conventions; important routines are `obj_som_compiler`, `obj_som_version`, `obj_som_copyright`, `obj_som_init_stab_section`, and `som_frob_file`. Risks come from one-shot global state (`*_seen` flags), in-place mutation of the input buffer while parsing quoted strings, and late stab count/size patching, so study the exact SOM debug-section layout before changing the stab initialization logic.
