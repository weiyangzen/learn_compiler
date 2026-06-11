# Research: sources/binutils-gdb/include/os9k.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/os9k.h`
- Purpose: OS-9000 i386 module-header layout and constants for module files.
- Important symbols: sync/revision/CRC constants (`MODSYNC`, `MODREV`, `CRCCON`), permission/type/language/attribute masks, constructor macros (`mktypelang`, `mkattrevs`), `mh_com` packed-as-bytes header layout, and convenience aliases like `MODNAME`.
- Dependencies: standalone C types like `u_char` are assumed to come from surrounding system headers; many legacy APIs are present only inside `#if 0`.
- Integration role: consumers parse/write module headers via explicit byte arrays rather than native-endian structs, which is ABI-safe across hosts.
- Risks/study notes: there is a visible typo in `N_M_PARITY` using `unisgned short`; as shown, this would not compile unless corrected elsewhere; several macros/casts (`Mh_com`) assume exact layout and unchecked pointer reinterpretation; much of the API surface is disabled, so this is mainly a format-definition header now.
