# Research: sources/binutils-gdb/gdb/dwarf2/dwo.h

Source group: `group-000297-b183c41e273d`
Grouped report: `Docs/researches/groups/group-000297-b183c41e273d_research.md`

## `sources/binutils-gdb/gdb/dwarf2/dwo.h`
Purpose: declares split-DWARF container types for DWO/DWP data. Important symbols: `dwo_sections`, `dwo_unit`, hash/equality functors keyed by `signature`, `dwo_file` with `cus`/`tus` sets and `find_tu`, plus `dwo_file_search` and identity based on `(dwo_name, comp_dir)`. Dependencies: section metadata, BFD wrapper, atomics, unordered sets, hashtab string hashing. Integration role: models physical or virtual DWO files and their units so readers can resolve split compile/type units and shared section bundles. Risks: identity rules rely on assumptions like uniqueness of signatures within a DWO and `(dwo_name, comp_dir)` uniqueness for file lookup; `per_cu` on `dwo_unit` is atomic because it is filled lazily. Study notes: comments explain the “virtual DWO file” abstraction for DWP packaging and the nontrivial semantics of `section` ownership and section-offset fields.
