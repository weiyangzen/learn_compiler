# Research: sources/bpf-next/lib/xz/xz_dec_bcj.c

Source group: `group-003988-7d48385165d9`
Grouped report: `Docs/researches/groups/group-003988-7d48385165d9_research.md`

## `sources/bpf-next/lib/xz/xz_dec_bcj.c`
- Purpose: BCJ filter layer for XZ decoding, converting architecture-specific branch/call/jump-relative encodings after LZMA2 output.
- Important symbols: `struct xz_dec_bcj`, per-arch filter functions like `bcj_x86()`, `bcj_arm64()`, `bcj_riscv()`, dispatcher `bcj_apply()`, buffering helpers `bcj_flush()`, main runner `xz_dec_bcj_run()`, lifecycle `xz_dec_bcj_create()` and `xz_dec_bcj_reset()`.
- Dependencies/config: compiled only under `XZ_DEC_BCJ`; individual architectures are further gated by `XZ_DEC_X86`, `..._POWERPC`, etc., derived from Kconfig via `xz_private.h`.
- Integration role: optional first filter in the XZ block filter chain, sitting between `xz_dec_stream` and `xz_dec_lzma2`.
- Risks: architecture-specific instruction rewriting is brittle and format-specific. The code must preserve partial-filter state across calls (`temp`, `ret`, `pos`, x86 mask state), so buffer boundary bugs are a primary concern. Single-call vs multi-call behavior also matters.
- Study notes: read `xz_dec_bcj_run()` first; it explains why the temp buffer exists. Then inspect only the target architecture decoders relevant to your platform.
