# Research: sources/binutils-gdb/binutils/coffgrok.c

Source group: `group-000155-77fd702be1c7`
Grouped report: `Docs/researches/groups/group-000155-77fd702be1c7_research.md`

## `sources/binutils-gdb/binutils/coffgrok.c`
- Purpose: parses a COFF BFD object into a simplified semantic tree (`coff_ofile`) containing sections, source files, scopes, symbols, types, locations, visibility, relocations, and line mappings.
- Important symbols:
  - Global parse state: `top_scope`, `file_scope`, `ofile`, `last_function_symbol`, `last_function_type`, `last_struct`, `last_enum`, `cur_sfile`, `tindex`, `syms`, `rawsyms`, `rawcount`, `abfd`.
  - Constructors/state transitions: `empty_scope`, `empty_symbol`, `push_scope`, `pop_scope`.
  - Section passes: `do_sections_p1` allocates/populates section shells; `do_sections_p2` fills relocations and resolves relocation symbols through `tindex`.
  - Symbol interpretation: `do_where`, `do_lines`, `do_type`, `do_visible`, `do_define`.
  - Main parser: `doit`; public entry: `coff_grok`.
- Dependencies:
  - Strong dependence on COFF internals: `coff/internal.h`, `libcoff.h`, `obj_raw_syments`, `obj_raw_syment_count`, `combined_entry_type`, storage-class constants (`C_FILE`, `C_FCN`, etc.), type encodings (`DT_ARY`, `DT_PTR`, `DT_FCN`).
  - Uses BFD for symtab canonicalization, relocation extraction, section traversal, and COFF-family checks.
  - Uses `bucomm` diagnostics heavily to handle corrupt binaries.
- Integration role:
  - Core translation layer from low-level COFF symbol/aux-entry representation into a tool-friendly IR consumed by `coffdump` and potentially format converters.
  - Maintains cross-references through `tindex`, enabling struct/enum refs and relocation-to-symbol resolution.
- Risks:
  - Parser is stateful and global, not reentrant/thread-safe.
  - Correctness relies on ordering assumptions in COFF symbol streams: `last_function_type`, `last_struct`, `last_enum`, and scope stack must be updated in the right sequence.
  - Many corruption guards were added for PR 17512-class cases, but pointer arithmetic and raw-index use remain sensitive areas.
  - Integer-width issues are partly mitigated with manual checks, yet many stored fields are `int` despite addresses/sizes coming from wider BFD types.
- Study notes:
  - The two-pass relocation handling is important: first allocate per-section relocation arrays, then fill them after symbol definitions exist.
  - `do_type` is the key decoder: base COFF type plus derived-type layers are folded into nested `coff_type` nodes.
  - File/function/block scopes are driven by COFF storage classes and special symbol names (`.bf`/`.ef`, `.bb`/`.eb` style semantics via `name[1]` checks).
