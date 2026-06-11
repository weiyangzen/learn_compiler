# Research: sources/binutils-gdb/binutils/windint.h

Source group: `group-000165-0fb2d7495290`
Grouped report: `Docs/researches/groups/group-000165-0fb2d7495290_research.md`

## `sources/binutils-gdb/binutils/windint.h`
Purpose: core internal schema for Windows resource handling. Key symbols/config: resource tree types (`rc_res_directory`, `rc_res_entry`, `rc_res_resource`, `rc_res_id`), packed on-disk structs (`bin_res_*`, `bin_dialog*`, `bin_menu*`, `bin_versioninfo`, etc.), large sets of resource/GUI constants, and `windres_bfd` plus endian-aware access function declarations. Integration/deps: shared by `windres` and `windmc`, depends on `winduni.h` and BFD scalar types, and defines the in-memory/on-disk contract for resource serialization. Risks/study: highly ABI-sensitive packed layouts, lots of magic constants, and wide shared surface area mean small definition changes can ripple through many encoders/decoders.
