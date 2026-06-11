# Research: sources/elfutils/src/strip.c

Source group: `group-004720-4dd92a059c80`
Grouped report: `Docs/researches/groups/group-004720-4dd92a059c80_research.md`

## `sources/elfutils/src/strip.c`
- Purpose: implements a full-featured ELF stripper that can remove debug/comment/custom sections, emit separate debug files with `.gnu_debuglink`, optionally resolve trivial debug-to-debug relocations, preserve timestamps, and even zero out section headers.
- Important symbols/configuration: CLI state includes `output_fname`, `debug_fname`, `debug_fname_embed`, `preserve_dates`, `remove_comment`, `remove_debug`, `remove_shdrs`, `permissive`, `reloc_debug`, `reloc_debug_only`, plus linked-list pattern sets `keep_secs`/`remove_secs`; `handle_elf()` is the main transformation engine; `remove_debug_relocations()`, `handle_debug_relocs()`, `update_shdrstrndx()`, and `relocate()` implement the tricky ABI-sensitive rewriting.
- Dependencies: `libelf`/`gelf`, `libebl`, `libdwelf`, `libeu`, `elf-knowledge.h`, and POSIX file APIs; wildcard matching uses `fnmatch(FNM_EXTMATCH)`.
- Integration role: `process_file()` opens the target, chooses in-place vs separate-output mode, builds `Elf` handles, and dispatches to `handle_elf()`; `handle_elf()` clones/rebuilds ELF state, renumbers sections/symbols, fixes dependent sections (`REL[A]`, `HASH`, `VERSYM`, `GROUP`), writes optional debug output, and finalizes the new ELF layout.
- Risks: the implementation is mutation-heavy and depends on many cross-section invariants, so section-index renumbering and symbol-table rewrites are a major correctness hotspot; relocation helpers use `int` locals for relocation fields like offsets/symbol indexes, which is narrower than several ELF types; archive handling is explicitly unsupported despite a dormant `handle_ar()` path; `--strip-sections` works by writing normal headers first and then patching/truncating the file afterward.
- Study notes: sections are first classified into keep/remove/debug-file buckets via `struct shdr_info`; separate debug-file generation may preserve section contents in both outputs via `debug_data`; `--reloc-debug-sections-only` clones the ELF, performs in-place debug-section relocation cleanup, and skips normal stripping.
