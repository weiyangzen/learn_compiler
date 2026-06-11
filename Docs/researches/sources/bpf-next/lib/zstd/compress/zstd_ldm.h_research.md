# Research: sources/bpf-next/lib/zstd/compress/zstd_ldm.h

Source group: `group-003992-410e810a110b`
Grouped report: `Docs/researches/groups/group-003992-410e810a110b_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_ldm.h`
Purpose: header for LDM configuration, sequence generation, and block-compression integration.

Important symbols/configuration:
- `ZSTD_LDM_DEFAULT_WINDOW_LOG` exposes the default window baseline.
- Declares the major API surface: hash-table fill, sequence generation, LDM-aware block compression, sequence skipping, and sizing helpers.

Dependencies/integration:
- Pulls types from `zstd_compress_internal.h` and `<linux/zstd.h>`.
- Documents caller obligations: `ZSTD_window_update()` must already reflect the whole input; `ZSTD_ldm_blockCompress()` assumes block-sized source but may consume oversized predefined sequences.

Risks:
- Header comments call out subtle usage rules, especially around skipping bytes not passed into `ZSTD_ldm_blockCompress()`.
- Footer comment says `#endif /* ZSTD_FAST_H */`, which appears to be a stale comment only; harmless but mildly misleading.

Study notes:
- Best starting point for understanding LDM public semantics before diving into `zstd_ldm.c`.
- Distinguishes the two skip functions more clearly than the implementation.
