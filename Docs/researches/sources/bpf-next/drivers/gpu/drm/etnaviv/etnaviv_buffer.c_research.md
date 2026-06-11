# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_buffer.c

Source group: `group-001637-8db63a203b93`
Grouped report: `Docs/researches/groups/group-001637-8db63a203b93_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_buffer.c`
- Purpose: ring-buffer and command-buffer submission logic for programming the Vivante FE, including MMU/context switches, pipe switches, cache flushes, sync points, and return links.
- Important symbols/configuration: `etnaviv_buffer_init()`, `etnaviv_buffer_end()`, `etnaviv_sync_point_queue()`, `etnaviv_buffer_queue()`, helper routines `etnaviv_cmd_select_pipe()`, `etnaviv_buffer_replace_wait()`, `etnaviv_buffer_reserve()`, and MMUv2/PTA config emitters.
- Dependencies: command emission macros from `etnaviv_buffer.h`, cmdbuf VA translation via `etnaviv_cmdbuf_get_va()`, GPU/MMU identity and state, feature bits from `common.xml.h`, state register headers, and flop-reset support.
- Integration role: this is the hardware submission assembler between validated userspace cmdbufs and the persistent kernel ring.
- Risks: correctness depends on precise patching order in `etnaviv_buffer_replace_wait()` with memory barriers; ring wrap and link target calculations must stay consistent with the active MMU context. Pipe switch and MMU flush logic are tightly hardware-specific.
- Study notes: `need_flush`, `switch_context`, and `switch_mmu_context` drive most control flow; the “return target” pattern explains how submitted user cmdbufs rejoin the kernel ring.
