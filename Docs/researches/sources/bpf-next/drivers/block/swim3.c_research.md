# Research: sources/bpf-next/drivers/block/swim3.c

Source group: `group-001068-3038a56cf114`
Grouped report: `Docs/researches/groups/group-001068-3038a56cf114_research.md`

## `sources/bpf-next/drivers/block/swim3.c`
Purpose: Power Mac SWIM3 floppy controller driver with interrupt-driven DMA transfers and explicit internal state machine.

Important symbols/configuration:
- State enum `swim_state`: `idle`, `locating`, `seeking`, `settling`, `do_transfer`, `jogging`, `available`, `revalidating`, `ejecting`.
- Core per-drive object `struct floppy_state` holds MMIO/DMA regs, IRQs, geometry, timers, waitqueue, current request, and tag set.
- Request path: `swim3_queue_rq()` computes CHS, sets state, and calls `act()`.
- State machine helpers: `act()`, `scan_track()`, `seek_track()`, `setup_transfer()`.
- Timeout handlers: `scan_timeout`, `seek_timeout`, `settle_timeout`, `xfer_timeout`.
- IRQ path: `swim3_interrupt()` advances state and completes/retries requests.
- Media/eject/open/ioctl handling similar in spirit to `swim.c` but much more elaborate.

Dependencies:
- PowerMac `macio`, DBDMA, media bay APIs, block layer, timers/IRQs.

Integration role:
- Full asynchronous floppy driver: blk-mq front end, SWIM3/MMIO controller state machine, and DMA engine integration.
- Supports removable-media semantics and media-bay events.

Risks:
- State machine complexity is high; correctness depends on careful ordering between timer, IRQ, and request lifecycle.
- Several legacy assumptions are hard-coded: 1.44MB geometry, one-sector write DMA setup, track/head calculations.
- Uses architecture-specific physical/bus address translation hack `swim3_phys_to_bus()` with `PCI_DRAM_OFFSET`.
- Error recovery retries up to five times and then fails requests.

Study notes:
- `grab_drive()` / `release_drive()` serialize exclusive controller use across opens, revalidation, and eject.
- `setup_transfer()` programs DBDMA differently for read vs write, including preamble/postamble emission for writes.
- `swim3_attach()` registers `fd*` disks and only unregisters block major when the first attach path fails before any live devices remain.
