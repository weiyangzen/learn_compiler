# Research: sources/binutils-gdb/zlib/inflate.c

Source group: `group-000672-af164769aa4d`
Grouped report: `Docs/researches/groups/group-000672-af164769aa4d_research.md`

## `sources/binutils-gdb/zlib/inflate.c`
- Purpose: main zlib inflate implementation, covering zlib/gzip/raw headers, dictionary handling, block decoding, trailer validation, synchronization, state copy/reset, and misc control APIs. Important symbols include `inflateReset*`, `inflateInit*`, `inflatePrime`, `inflate`, `inflateEnd`, `inflateSetDictionary`, `inflateSync`, `inflateCopy`, `inflateValidate`, `inflateMark`, `inflateCodesUsed`, plus helpers `inflateStateCheck`, `fixedtables`, `updatewindow`.
- Dependencies/integration: central consumer of `inflate.h`, `inffast.h`, `inftrees.h`, `zutil.h`, optional `inffixed.h`, and gzip CRC helpers under `GUNZIP`; it is the core decompressor behind higher-level gzip and example tooling. Risks/study notes: this is a dense state machine with many compile-time feature paths (`NO_GZIP`, `MAKEFIXED`, `BUILDFIXED`, strict/invalid-distance modes); understanding `state->mode`, bit-buffer macros, and `inf_leave` accounting is the key to safe modification.
