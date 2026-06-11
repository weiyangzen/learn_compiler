# Research: sources/bpf-next/fs/jffs2/compr_rubin.c

Source group: `group-003597-4674ec960ab9`
Grouped report: `Docs/researches/groups/group-003597-4674ec960ab9_research.md`

## `sources/bpf-next/fs/jffs2/compr_rubin.c`
- Purpose: Rubin arithmetic-coding-based codecs, including dynamic Rubin and legacy Rubin-MIPS decompression support.
- Important symbols/config: arithmetic state structs `pushpull` and `rubin_state`, bit probability tables (`bits_mips`, `BIT_DIVIDER_MIPS`), low-level `encode()/decode()`, shared `rubin_do_compress()/rubin_do_decompress()`, and registered descriptors for `rubinmips` and `dynrubin`.
- Dependencies: JFFS2 compressor framework plus raw kernel/JFFS2 headers.
- Integration role: mainly backward-compatibility and optional compression support; both backends are compile-time disabled for compression by macros in `compr.h`.
- Risks: compressor ID mapping is visually surprising: `jffs2_rubinmips_comp.compr = JFFS2_COMPR_DYNRUBIN` and `jffs2_dynrubin_comp.compr = JFFS2_COMPR_RUBINMIPS`; `jffs2_rubinmips_comp` has `compress = NULL`, so it is decompression-only here; arithmetic coder has dense state transitions and limited inline validation.
- Study notes: `dynrubin` prepends 8 per-bit probability bytes to the stream; `rubinmips` uses fixed probabilities; the code deliberately keeps an old `rubinmips` compressor path disabled with `#if 0`.
