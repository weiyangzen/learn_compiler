# Research: sources/bpf-next/drivers/video/fbdev/pxa3xx-gcu.c

Source group: `group-003495-ba828025cfd1`
Grouped report: `Docs/researches/groups/group-003495-ba828025cfd1_research.md`

## `sources/bpf-next/drivers/video/fbdev/pxa3xx-gcu.c`
- Purpose: Kernel-side command submission driver for the PXA3xx Graphics Controller Unit, intended to pair with DirectFB userspace via `write()`, `ioctl()`, and `mmap()`.
- Important symbols/config:
  - `pxa3xx_gcu_priv` owns MMIO, clock, shared DMA block, miscdevice, waitqueues, spinlock, and linked lists of batch buffers (`free`, `ready`, `running`).
  - `pxa3xx_gcu_shared` is a shared-memory control/statistics block; `SHARED_SIZE` page-aligns it.
  - `pxa3xx_gcu_reset()`, `run_ready()`, `flush_running()`, IRQ handler, and wait helpers implement the batch-ring execution model.
  - User API is very small: `PXA3XX_GCU_IOCTL_RESET`, `PXA3XX_GCU_IOCTL_WAIT_IDLE`, `write()` for batch submission, `mmap()` for shared block or raw MMIO.
- Dependencies/integration:
  - Platform driver with optional DT match `"marvell,pxa300-gcu"`.
  - Uses DMA coherent memory for the shared ring and per-batch command buffers, plus a miscdevice on fixed minor `PXA3XX_GCU_MINOR`.
  - Direct userspace MMIO mapping makes this tightly coupled to a matching userspace driver.
- Risks:
  - Strong ABI coupling: `struct pxa3xx_gcu_shared`, ioctl numbers, and mmap layout must match userspace exactly.
  - Exposes controller MMIO directly to userspace through `mmap()`, which is powerful but fragile.
  - `pxa3xx_gcu_free_buffers()` frees only the `free` list; correctness depends on `remove()` first waiting idle so no buffers remain in `ready`/`running`.
  - Timeouts in `wait_idle`/`wait_free` are heuristic and infer hangs from unchanged register state.
- Study notes:
  - The queue model is simpler than it looks: userspace writes one batch, kernel appends end marker, queues DMA address, hardware consumes indirect buffers.
  - Read `write()` + `run_ready()` + IRQ handler together.
  - Debug macros (`QPRINT`, `QDUMP`, `QERROR`) encode the ring-buffer execution state well.
