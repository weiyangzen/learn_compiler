# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-cmd-queue.h

Source group: `group-000777-3101321630d7`
Grouped report: `Docs/researches/groups/group-000777-3101321630d7_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-cmd-queue.h`
- Purpose: common inline infrastructure for Octeon hardware command queues used by PKO/ZIP/DFA/RAID/DMA; it abstracts chained command buffers, queue state layout, and queue-local locking while leaving device-specific validation/doorbell writes to wrappers.
- Important symbols: `cvmx_cmd_queue_id_t` encodes unit in high 16 bits and subqueue in low 16; `cvmx_cmd_queue_result_t` defines allocation/depth/setup errors; `__cvmx_cmd_queue_state_t` packs queue metadata into bitfields (`max_depth`, `fpa_pool`, `base_ptr_div128`, `pool_size_m1`, `index`, `now_serving`); `__cvmx_cmd_queue_all_state_t` stores per-queue tickets and states.
- Core logic: `__cvmx_cmd_queue_get_index()` maps queue IDs into a fixed 256-slot-per-unit layout optimized for PKO cache placement; `__cvmx_cmd_queue_lock()` is a MIPS `ll/sc` ticket lock with spin-delay based on tickets ahead; `cvmx_cmd_queue_write`, `write2`, `write3` append words, allocate a new FPA buffer when the current one fills, and chain buffers by writing the next-buffer physical pointer into the last slot.
- Dependencies/integration: includes `linux/prefetch.h`, `asm/compiler.h`, `cvmx-fpa.h`; depends on `cvmx_phys_to_ptr`, `cvmx_ptr_to_phys`, `cvmx_fpa_alloc`, `CVMX_SYNCWS`, and external shared state `__cvmx_cmd_queue_state_ptr`; initialization/shutdown/length/buffer access are declared extern and expected elsewhere.
- Risks/study notes: queue index logic explicitly assumes `<=256` queues per unit and a 16-way layout; `pool_size_m1` naming is subtle because boundary checks use `<` and reserve the final entry for chaining; disabling locking is legal but unsafe unless higher-level exclusivity exists; max-depth enforcement is compile-time disabled by default because it calls `cvmx_cmd_queue_length()` and is performance-sensitive.
