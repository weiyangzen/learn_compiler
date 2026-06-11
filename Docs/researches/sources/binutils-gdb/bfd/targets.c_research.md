# Research: sources/binutils-gdb/bfd/targets.c

Source group: `group-000150-3cbcc062b091`
Grouped report: `Docs/researches/groups/group-000150-3cbcc062b091_research.md`

## `sources/binutils-gdb/bfd/targets.c`
- Purpose: global registry and selection logic for BFD target vectors, plus core documentation for the `bfd_target` vtable shape.
- Important symbols: `_bfd_target_vector`, `bfd_target_vector`, `bfd_default_vector`, `_bfd_associated_vector`, `bfd_target_match[]`, `find_target`, `bfd_set_default_target`, `bfd_find_target`, `bfd_get_target_info`, `bfd_target_list`, `bfd_iterate_over_targets`, `bfd_flavour_name`.
- Dependencies: consumes many externally defined `bfd_target` instances from back-end files; uses `fnmatch` for triplet matching and generated `targmatch.h` for config-triplet mapping. The big doc block also defines the jump-table macro contracts used throughout BFD.
- Integration role: this is the front door for selecting object-format handlers during open/probe. It also exposes enumeration APIs and basic metadata queries used by tools and linkers.
- Risks: the static vector is compile-time configured with many `#ifdef`s, so build configuration materially changes target resolution; ambiguous names are resolved by linear search order and optional associated-vector preference elsewhere; `bfd_get_target_info` uses a fixed 50-byte stack buffer when trimming hyphenated target names.
- Study notes: read this in two layers: first the long `bfd_target` API contract, then the concrete runtime selection code. The generated `bfd_target_match[]` bridge is important for understanding triplet-to-vector resolution.
