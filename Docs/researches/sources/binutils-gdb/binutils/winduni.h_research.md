# Research: sources/binutils-gdb/binutils/winduni.h

Source group: `group-000165-0fb2d7495290`
Grouped report: `Docs/researches/groups/group-000165-0fb2d7495290_research.md`

## `sources/binutils-gdb/binutils/winduni.h`
Purpose: declaration header for the resource/message Unicode layer. Key symbols: `unichar`, `rc_uint_type` guard, escape constants, codepage constants (`CP_UTF7`, `CP_UTF8`, `CP_UTF16`, `CP_ACP`, `CP_OEM`), `wind_language_t`, `local_iconv_map`, and the conversion/printing APIs. Integration/deps: shared by both `windres` and `windmc`, and deliberately avoids including `windres.h` to sidestep Windows header conflicts. Risks/study: custom codepage sentinels and shared typedef guards make include order and type consistency important.
