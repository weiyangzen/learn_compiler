# Research: sources/bpf-next/mm/dmapool_test.c

Source group: `group-003997-2aa900ba817b`
Grouped report: `Docs/researches/groups/group-003997-2aa900ba817b_research.md`

## `sources/bpf-next/mm/dmapool_test.c`
Purpose: module-init timing/functional smoke test for `dma_pool`. It creates several pool geometries, repeatedly allocates/frees many blocks, and prints timing.

Important symbols/configuration:
- `pool_parms[]` defines tested `(size, align, boundary)` combinations, including a boundary-constrained non-power-of-two size case.
- `nr_blocks()` scales test pressure from page size and clamps between `1024` and `8192`.
- `dmapool_test_alloc()` exercises repeated `dma_pool_alloc()` / `dma_pool_free()` with rollback on partial failure.
- `module_init(dmapool_checks)` runs the test automatically when loaded.

Dependencies/integration:
- Uses a synthetic `struct device test_dev`, sets DMA ops/mask, registers it, then uses normal `dma_pool_create/destroy`.
- Depends on kernel timing via `ktime_get()` / `ktime_us_delta()` and prints results with `printk`.

Risks:
- It is a benchmark-like module, not a strict verifier: success criteria are mostly allocation completion.
- Global `pool` and `test_dev` make it single-instance/simple, not concurrent or reusable.
- `test_dev.release` is assigned after `device_register()`, which is visible in this snippet and worth double-checking in broader kernel device-lifecycle expectations.

Study notes:
- Useful as a minimal example of DMA pool API setup, especially DMA mask/device registration requirements.
- The `68-byte, 32-byte align, 4096 boundary` case is the most interesting for allocator subdivision behavior.
