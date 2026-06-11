# Research: sources/bpf-next/lib/xz/xz_dec_stream.c

Source group: `group-003988-7d48385165d9`
Grouped report: `Docs/researches/groups/group-003988-7d48385165d9_research.md`

## `sources/bpf-next/lib/xz/xz_dec_stream.c`
- Purpose: `.xz` container decoder that parses stream headers, block headers, filter chain metadata, block bodies, index, padding, checks, and stream footer around the LZMA2/BCJ engines.
- Important symbols: `struct xz_dec`, `dec_vli()`, `dec_block()`, `dec_index()`, `crc32_validate()`, `dec_stream_header()`, `dec_stream_footer()`, `dec_block_header()`, `dec_main()`, public API `xz_dec_run()`, `xz_dec_init()`, `xz_dec_reset()`, `xz_dec_end()`.
- Dependencies/config: uses `xz_private.h`, `xz_stream.h`, `xz_dec_lzma2`, and optionally `xz_dec_bcj`. `XZ_DEC_ANY_CHECK` changes handling of unsupported integrity checks from hard failure to “accept but skip”.
- Integration role: top-level streaming API exported through `xz_dec_syms.c`; this is what kernel users call for full `.xz` streams.
- Risks: layered state machine with many incremental-IO paths. Correct accounting of compressed/uncompressed sizes, VLI parsing, index hash validation, and block/check padding is central to corruption detection. Multi-call vs single-call error handling differs intentionally.
- Study notes: `dec_main()` is the control spine. Keep the `sequence` enum and `block/index/temp` substructures in mind while reading; most helpers update exactly one of those sub-states.
