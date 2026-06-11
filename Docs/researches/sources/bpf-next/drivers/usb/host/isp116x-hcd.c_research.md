# Research: sources/bpf-next/drivers/usb/host/isp116x-hcd.c

Source group: `group-003433-5105d09b5672`
Grouped report: `Docs/researches/groups/group-003433-5105d09b5672_research.md`

## `sources/bpf-next/drivers/usb/host/isp116x-hcd.c`
- Purpose: Philips/NXP ISP116x USB 1.1 host-controller driver implementing async + interrupt scheduling, PTD FIFO packing/unpacking, root-hub operations, probe/remove, and PM support.
- Important symbols/config: FIFO helpers `write_ptddata_to_fifo()`/`read_ptddata_from_fifo()`, scheduling pipeline `preproc_atl_queue()`/`pack_fifo()`/`unpack_fifo()`/`postproc_atl_queue()`, request lifecycle `start_atl_transfers()`/`finish_atl_transfers()`/`finish_request()`, URB APIs `isp116x_urb_enqueue()/dequeue()`, root-hub ops, reset/start/stop, and optional debugfs support. Compile-time timing selection uses `USE_PLATFORM_DELAY` and optionally `USE_NDELAY`.
- Dependencies: shared hardware definitions in `isp116x.h`, Linux HCD core, platform resources/MMIO, board-specific `isp116x_platform_data`, debugfs, PM, and PTD status/error mapping.
- Integration role: full HCD implementation for a parallel/MMIO-attached USB 1.1 controller. It maintains separate async and periodic schedules and writes PTDs plus data into the controller FIFO each frame.
- Risks/study notes: isochronous transfers are explicitly unsupported. Scheduling is frame-budget based but chip-specific, with SOF/ATL interrupt mode switching when periodic transfers exist. Many paths assume tight chip timing and platform delay correctness; broken board delay hooks can make the whole driver nonfunctional.
