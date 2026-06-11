# Research: sources/binutils-gdb/bfd/plugin.h

Source group: `group-000146-9b659a0250ae`
Grouped report: `Docs/researches/groups/group-000146-9b659a0250ae_research.md`

## `sources/binutils-gdb/bfd/plugin.h`

- Purpose: public/internal header for BFD plugin support, exposing the minimal API used by the rest of BFD/binutils to configure plugin loading, query plugin-target status, and register alternate `object_p` handlers.
- Important symbols/configuration: gated entirely by `BFD_SUPPORTS_PLUGINS`; exported functions include `bfd_plugin_set_program_name`, `bfd_plugin_open_input`, `bfd_plugin_set_plugin`, `bfd_link_plugin_object_p`, `register_ld_plugin_object_p`, and `bfd_plugin_close_file_descriptor`; inline helpers `bfd_plugin_vec()` and `bfd_plugin_target_p()` expose the `plugin` pseudo-target.
- Dependencies: BFD core types (`bfd`, `bfd_target`, `bfd_cleanup`) and `struct ld_plugin_input_file`. The disabled branch provides no-op stubs, preserving call sites without extra `#ifdef`s elsewhere.
- Integration role: this is the compile-time seam between plugin-aware and plugin-free builds. Callers can always include it; behavior collapses to stubs when plugin support is off.
- Risks: the header surface is intentionally thin, so most semantics live in `plugin.c`; callers must not assume plugin support unless `bfd_plugin_vec()` is non-NULL / stubs are active. The `register_ld_plugin_object_p` hook can replace normal plugin probing, so call ordering matters.
- Study notes: treat this as the dispatch contract for the plugin backend rather than as a source of logic. The `#if BFD_SUPPORTS_PLUGINS` split is the main thing to remember.
