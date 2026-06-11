# Research: sources/binutils-gdb/include/ctf.h

Source group: `group-000479-709279ccb789`
Grouped report: `Docs/researches/groups/group-000479-709279ccb789_research.md`

## `sources/binutils-gdb/include/ctf.h`
- Purpose: on-disk/in-memory format definition for Compact C Type Format, including headers, type encodings, section layout, archive format, and versioned wire structs.
- Important symbols/configuration: limits like `CTF_MAX_TYPE`, `CTF_MAX_VLEN`, version constants `CTF_VERSION_1`/`_2`/`_3`, header flags `CTF_F_*`, v1/v2 header/type structs, info/name packing macros (`CTF_V*_INFO_*`, `CTF_TYPE_INFO`, `CTF_TYPE_NAME`), kind enums `CTF_K_*`, integer/float encoding macros, slice/array/member/enum/archive structs.
- Dependencies: standard integer/types headers only; designed for use by `libctf` and API consumers.
- Integration role: canonical ABI/schema definition used by readers, writers, linkers, and dump tools. `ctf-api.h` builds its higher-level API directly on these representations.
- Risks: comments explicitly warn that every field must be mirrored in endianness-swapping machinery; version-upgrade behavior is subtle (`CTF_VERSION_1_UPGRADED_3`); packed bitfields/macros hide parent/child type-ID boundaries and string-table multiplexing; archive header is fixed little-endian regardless of host.
- Study notes: the most important conceptual split is between metadata sections (labels/object/function/variable/string) and the graph-like type section. For type decoding, learn `ctt_info`, `ctt_name`, and large-size/member-offset escape conventions first.
