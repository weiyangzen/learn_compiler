# Research: sources/bpf-next/lib/zstd/zstd_compress_module.c

Source group: `group-003994-ec6b14c4742b`
Grouped report: `Docs/researches/groups/group-003994-ec6b14c4742b_research.md`

## `sources/bpf-next/lib/zstd/zstd_compress_module.c`
- Purpose: Linux-facing wrapper module around libzstd compression APIs.
- Important symbols: `zstd_cctx_init()` translates Linux `zstd_parameters` into a sequence of `ZSTD_CCtx_setParameter()` calls; exports helpers for compression levels, parameter derivation, workspace estimation, static/dynamic CCtx/CDict creation, one-shot compression, streaming compression, and external sequence producer registration.
- Configuration: special workspace-bound helpers register a `dummy_external_sequence_producer()` so sizing includes sequence-producer support; `pledged_src_size == 0` is translated to `ZSTD_CONTENTSIZE_UNKNOWN` for stream APIs.
- Dependencies: public kernel zstd API from `<linux/zstd.h>`, internal libzstd compression APIs, and kernel module/export infrastructure.
- Integration role: presents a stable kernel module surface while delegating real work to embedded libzstd. It is the compression-side analogue of `zstd_decompress_module.c`.
- Risks: wrapper initialization is strict and parameter-by-parameter; if libzstd adds/removes tunables, this adapter can drift. The external-sequence workspace calculations rely on registering a dummy producer with the same structural costs as a real one.
- Study notes: the file is mostly thin wrappers. The most nontrivial logic is context initialization and the workspace-bound variants for external sequence producers.
