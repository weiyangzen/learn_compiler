# Research: sources/binutils-gdb/bfd/plugin.c

Source group: `group-000146-9b659a0250ae`
Grouped report: `Docs/researches/groups/group-000146-9b659a0250ae_research.md`

## `sources/binutils-gdb/bfd/plugin.c`

- Purpose: BFD plugin target and runtime loader for linker plugins, primarily LTO/IR flows. It lets external plugins claim files, provide symbol tables, and expose IR objects as synthetic BFD objects.
- Important symbols/configuration: `plugin_list_entry` stores per-plugin handlers (`claim_file`, `claim_file_v2`, `all_symbols_read`, `cleanup_handler`, `has_symbol_type`); `plugin_data_struct` stores plugin-provided symbols plus extracted “object only” symbols; `bfd_plugin_open_input` exposes stable file descriptors/offsets to plugins; `try_load_plugin`, `build_plugin_list`, and `load_plugin` manage plugin discovery/loading; `bfd_plugin_object_p` is the format probe; `bfd_plugin_canonicalize_symtab` fabricates BFD symbols; `plugin_vec` registers the pseudo-target.
- Dependencies: dynamic loading via `dlopen`/`dlsym` or Windows shims, `plugin-api.h`, `plugin.h`, `libbfd.h`, `libiberty` helpers like `make_relative_prefix` and `concat`, filesystem APIs, and BFD allocation/symbol helpers. It also depends on archive semantics (`thin` vs normal archives) and LTO-specific concepts like `bfd_extract_object_only_section`.
- Integration role: this file bridges linker plugins into BFD by translating plugin callbacks into a BFD object model. Claimed files become `plugin`-target BFDs with synthetic sections/symbols, letting the rest of binutils treat IR inputs as if they were ordinary objects during symbol resolution and link planning.
- Risks: global state (`plugin_list`, `current_plugin`, `plugin_name`, `has_plugin_list`) is process-wide and not thread-safe. Plugin hooks are cached in global structs and reused per load attempt, so correctness depends on serialized plugin use. File-descriptor management is subtle, especially for archive members and descriptor exhaustion. Synthetic section assignment is heuristic (`text`/`data`/`bss`/`common`) and can lose fidelity versus real object layout. Many backend operations are intentionally unsupported and guarded by `BFD_ASSERT (0)`, so misuse outside the expected linker-plugin path will abort.
- Study notes: the key flow is `bfd_plugin_object_p -> load_plugin/try_load_plugin -> claim_file -> add_symbols -> bfd_plugin_canonicalize_symtab`. Also study `bfd_plugin_get_symbols_in_object_only`, which merges plugin symbols with symbols recovered from an extracted native-object section in mixed LTO objects.
