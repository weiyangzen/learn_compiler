# Research: sources/bpf-next/lib/xz/Makefile

Source group: `group-003988-7d48385165d9`
Grouped report: `Docs/researches/groups/group-003988-7d48385165d9_research.md`

## `sources/bpf-next/lib/xz/Makefile`
- Purpose: build wiring for the XZ decoder objects.
- Important symbols/configuration: `xz_dec.o` is composed from `xz_dec_syms.o`, `xz_dec_stream.o`, `xz_dec_lzma2.o`, plus `xz_dec_bcj.o` when `CONFIG_XZ_DEC_BCJ` is enabled. `xz_dec_test.o` builds separately under `CONFIG_XZ_DEC_TEST`.
- Dependencies/config: mirrors `Kconfig` feature gating; there is no `xz_crc32.o` here, implying CRC can come from other plumbing depending on configuration/macros.
- Integration role: defines the binary composition and which translation units are linked into the decoder module/object.
- Risks: feature mismatches between this file and `xz_private.h` macro expectations would surface as missing symbols or dead code.
- Study notes: useful for understanding which source files are part of the decoder core versus test harness.
