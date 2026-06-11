# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_hfi.c

Source group: `group-001711-83a89abf67a3`
Grouped report: `Docs/researches/groups/group-001711-83a89abf67a3_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_hfi.c`
- Purpose: host-side HFI transport and boot/runtime message orchestration between the kernel driver and GMU firmware.
- Important symbols:
  - `a6xx_hfi_queue_read` / `a6xx_hfi_queue_write`: shared-memory ring I/O with `dma_mb()`, `READ_ONCE`/`WRITE_ONCE`, history tracking, and non-legacy 4-dword alignment.
  - `a6xx_hfi_wait_for_msg_interrupt`, `a6xx_hfi_wait_for_ack`, `a6xx_hfi_send_msg`: synchronous request/ack path, including sequence numbering packed into the first dword.
  - `a6xx_hfi_send_perf_table*`, `a8xx_hfi_send_perf_table`: performance-vote table builders for legacy A6xx, newer A6xx, and A8xx table ABI.
  - `a6xx_hfi_send_bw_table` plus many `*_build_bw_table` helpers: bandwidth/CNOC vote tables, mostly hardcoded per GPU family, with `a6xx_generate_bw_table` as the data-driven path using BCM names and `cmd_db_read_addr()`.
  - `a6xx_hfi_start`, `a6xx_hfi_start_v1`, `a6xx_hfi_stop`, `a6xx_hfi_init`: boot sequencing and queue-table initialization.
- Dependencies: `a6xx_hfi.h` ABI structs/macros, GMU register helpers (`gmu_write`, `gmu_poll_timeout`), GPU-family predicates (`adreno_is_*`), Qualcomm command DB / TCS macros, completion handling during fault coredump.
- Integration role: this is the control-plane glue for GMU bringup and runtime policy changes such as perf/bw votes, IFPC enablement, ACD enablement, and slumber preparation.
- Risks:
  - `a8xx_hfi_send_perf_table()` allocates with `kzalloc()` and dereferences `tbl` without a null check.
  - `BUG_ON(HFI_HEADER_SIZE(hdr) > dwords)` turns malformed/corrupt firmware traffic into a hard kernel crash by design.
  - Many BW tables are hardcoded magic values with `TODO: bus scaling`; correctness depends on matching silicon.
  - Legacy/non-legacy queue semantics differ in queue IDs and padding rules; easy place for firmware ABI drift.
- Study notes: follow `a6xx_hfi_send_msg()` first, then the two startup paths (`legacy` vs non-legacy). The header layout is `seqnum | type | size | id`, and most higher-level behavior reduces to populating ABI structs and sending them through that path.
