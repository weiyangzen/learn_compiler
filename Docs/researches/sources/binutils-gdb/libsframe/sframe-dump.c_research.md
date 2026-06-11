# Research: sources/binutils-gdb/libsframe/sframe-dump.c

Source group: `group-000529-669534d9b467`
Grouped report: `Docs/researches/groups/group-000529-669534d9b467_research.md`

## `sources/binutils-gdb/libsframe/sframe-dump.c`
- Implements textual dumping of decoded `.sframe` contents, turning `sframe_decoder_ctx` data into human-readable header/FDE/FRE tables.
- Key symbols: ABI register maps (`amd64`, `aarch64`, `s390x`), `dump_sframe_header`, `dump_sframe_func_fres_simple`, `dump_sframe_func_fres_flex`, and top-level `dump_sframe`.
- Depends entirely on decoder/accessor APIs from `sframe-impl.h`/`sframe.c`, plus many format macros from `sframe-api.h` transitively.
- Integration role: diagnostic/inspection layer for developers and binutils-style tooling, including support for both legacy V2 and current V3 data.
- Architecture-specific handling is explicit: aarch64/s390x ABI checks, s390x register-number-in-offset encoding for V2, and flex-FDE register/control-word decoding for V3.
- Risks/study notes: unsupported ABI/version paths use `sframe_assert(false)` rather than recoverable errors; in non-assert builds that can degrade into null dereferences or silent bad output. Formatting logic also mixes `sprintf/strcat` into fixed buffers, so any future larger textual encodings should be audited carefully.
