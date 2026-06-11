# Research: sources/bpf-next/lib/xz/xz_dec_syms.c

Source group: `group-003988-7d48385165d9`
Grouped report: `Docs/researches/groups/group-003988-7d48385165d9_research.md`

## `sources/bpf-next/lib/xz/xz_dec_syms.c`
- Purpose: export surface and module metadata for the XZ decoder.
- Important symbols: exports `xz_dec_init`, `xz_dec_reset`, `xz_dec_run`, `xz_dec_end`, plus MicroLZMA exports when `CONFIG_XZ_DEC_MICROLZMA` is enabled.
- Dependencies/config: depends on public `<linux/xz.h>` and module infrastructure.
- Integration role: thin ABI bridge making the decoder available to other kernel code and modules.
- Risks: none algorithmic here; the main concern is keeping exports aligned with configured features.
- Study notes: this file is useful to confirm the intended public API of the subtree.
