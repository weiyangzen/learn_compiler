# Research: sources/bpf-next/drivers/misc/sgi-gru/grukservices.c

Source group: `group-002310-8fc78738bdc5`
Grouped report: `Docs/researches/groups/group-002310-8fc78738bdc5_research.md`

## `sources/bpf-next/drivers/misc/sgi-gru/grukservices.c`
- Purpose: kernel-side GRU service layer for reserving/loading kernel GRU contexts, exposing async GRU resource reservation, message-queue send/receive helpers, GPA read/copy helpers, and internal startup quicktests.
- Important symbols/config: `gru_load_kernel_context()`, `gru_lock_kernel_context()`, `gru_get_cpu_resources()`, async handle macros `ASYNC_*`, retry policy `EXCEPTION_RETRY_LIMIT`, message queue status constants `MQS_*`, per-CPU kernel reservation sizes `GRU_NUM_KERNEL_CBR` and `GRU_NUM_KERNEL_DSR_BYTES`.
- Dependencies: relies heavily on GRU core state from `grutables.h` and low-level instruction/handle helpers from `gru.h`, `gru_instructions.h`, and `grulib.h`; NUMA/blade topology comes from UV (`uv_hub.h`).
- Integration role: this is the service surface used by other kernel code, including SGI XP/UV code, to perform GRU-backed cross-partition messaging and physical-address memory operations without directly managing GRU context lifecycle.
- Risks: kernel-context load/unload can sleep and steals user contexts under pressure; `gru_free_kernel_contexts()` deliberately skips busy contexts; message-queue recovery paths are subtle and depend on GRU substatus correctness; `gru_abort()` panics on fatal errors; quicktests mutate real GRU resources and are debug-oriented.
- Study notes: the message queue implementation is split-ring style with half-queue flipping via AMO/CAS on `gru_mesq_head`; async reservations are currently one-per-blade; exception handling retries only selected causes and reissues by setting `icmd = 1`.
