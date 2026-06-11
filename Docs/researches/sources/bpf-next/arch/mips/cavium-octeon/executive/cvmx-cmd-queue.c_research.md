# Research: sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-cmd-queue.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-cmd-queue.c`
- Purpose: manages hardware command queues backed by FPA buffers and bootmem state.
- Important symbols: global `__cvmx_cmd_queue_state_ptr`; `__cvmx_cmd_queue_init_state_ptr()` allocates/fetches shared queue state, preferring reserved 32-bit memory if configured; `cvmx_cmd_queue_initialize()` validates parameters, allocates the initial FPA buffer, and seeds queue state; `cvmx_cmd_queue_shutdown()`, `cvmx_cmd_queue_length()`, and `cvmx_cmd_queue_buffer()` provide teardown/query/raw access.
- Dependencies/integration: depends on bootmem named blocks, FPA enablement/allocation, PKO/NPEI register layouts, and config `CONFIG_CAVIUM_RESERVE32`.
- Risks: shared-memory reuse means mismatched initialization parameters are fatal; queue length support is only partially implemented by queue type; hardware must be stopped before shutdown or buffers may be freed while active.
