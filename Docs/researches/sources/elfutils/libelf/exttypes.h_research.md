# Research: sources/elfutils/libelf/exttypes.h

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/exttypes.h`
Defines “external” packed-on-disk ELF field and record types using fixed-size `char[...]` arrays keyed by `ELF{32,64}_FSZ_*`. The file depends on `abstract.h` metaprogramming hooks (`START/END/TYPE_NAME/...`) to synthesize `Ext_` structs for headers, symbols, relocations, notes, versioning, auxv, and compression headers; this is central to size/translation code because it models file layout independently from in-memory C structs. Risk/study note: this header is macro-driven and only makes sense together with `libelfP.h` size constants and `abstract.h`.
