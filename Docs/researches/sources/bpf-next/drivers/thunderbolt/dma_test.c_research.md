# Research: sources/bpf-next/drivers/thunderbolt/dma_test.c

Source group: `group-003369-61f6cca99af7`
Grouped report: `Docs/researches/groups/group-003369-61f6cca99af7_research.md`

## `sources/bpf-next/drivers/thunderbolt/dma_test.c`
- Purpose: debug/test driver exposing a Thunderbolt XDomain DMA traffic test via debugfs.
- Important symbols/config:
  - Ring sizing and packet parameters: `DMA_TEST_TX_RING_SIZE`, `DMA_TEST_RX_RING_SIZE`, `DMA_TEST_FRAME_SIZE`, `DMA_TEST_MAX_PACKETS`.
  - `struct dma_test` tracks XDomain service binding, TX/RX rings, hop IDs, packet counters, expected link characteristics, error/result state, completion, lock, debugfs directory.
  - `dma_test_start_rings()` allocates rings/hop IDs, optionally enables E2E flow control for loopback cases, enables XDomain paths, and starts rings.
  - `dma_test_submit_rx()` / `dma_test_submit_tx()` allocate per-frame buffers, DMA-map them, and queue `ring_frame`s.
  - `DMA_TEST_DEBUGFS_ATTR(...)` macro generates validated debugfs setters/getters for lanes/speed/packet counts.
  - `test_store()` is the main test execution path; `status_show()` reports outcome.
  - Module init builds the service property directory (`"dma_test"`) and registers a `tb_service_driver`.
- Dependencies: Thunderbolt service/XDomain APIs, ring APIs from NHI layer, DMA mapping APIs, debugfs, property directory helpers.
- Integration role: end-to-end exerciser for DMA rings and XDomain path setup; validates link speed/width/bonding and packet integrity from userspace-triggered debugfs writes.
- Risks:
  - `dma_test_pattern` is filled through `((u32 *)dma_test_pattern)[i] = data_value++` while `data_value` is `u64`; only low 32 bits are stored.
  - Cleanup relies on callbacks after ring stop; partial submission failures depend on ring teardown correctness.
  - Test serialization is per-service via `dt->lock`, but debugfs removal during activity only removes entries, not active in-flight test state.
- Study notes: useful for understanding how higher layers consume `tb_ring_*`, `tb_xdomain_enable_paths()`, and service discovery/property registration.
