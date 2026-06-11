# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_engine_cs.c

Source group: `group-001680-e8692a03f053`
Grouped report: `Docs/researches/groups/group-001680-e8692a03f053_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_engine_cs.c`
Purpose: command-streamer performance and metadata selftests, mostly around timestamping and basic engine descriptors.

Important symbols/configuration:
- Performance helpers: `perf_begin()/perf_end()`, `timestamp_reg()`, `write_timestamp()`, `trifilter()`.
- Batch builders: `create_empty_batch()`, `create_nop_batch()`.
- Perf tests: `perf_mi_bb_start()` measures `MI_BATCH_BUFFER_START` overhead; `perf_mi_noop()` estimates 16K `MI_NOOP` batch cost.
- Mock-only validation: `intel_mmio_bases_check()` checks `intel_engines[].mmio_bases` ordering and validity.
- Entrypoints: `intel_engine_cs_perf_selftests()` and `intel_engine_cs_mock_selftests()`.

Dependencies:
- Uses ring emission, kernel contexts, VMA/object helpers, GT PM/RPS boosting, and global engine metadata tables (`intel_engines`, `engine_info`).

Integration role:
- Benchmarks low-level CS instruction costs and sanity-checks engine MMIO-base metadata used elsewhere for register addressing.

Risks:
- Perf tests assume timestamps and waits are reliable within short timeouts; noisy platforms may make results variable.
- `cmp_u32()` returns `*a - *b`; acceptable here but relies on unsigned subtraction being safe for the small compared values used in sorting.

Study notes:
- `intel_mmio_bases_check()` is a compact validator for engine descriptor tables; useful if studying how MMIO base selection varies by graphics version.
- The perf tests write results into request HWSP slots (`rq->hwsp_seqno[]`), showing one way selftests read GPU timing without extra buffers.
