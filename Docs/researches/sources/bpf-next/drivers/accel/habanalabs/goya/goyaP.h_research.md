# Research: sources/bpf-next/drivers/accel/habanalabs/goya/goyaP.h

Source group: `group-000986-5cab67f7ee9a`
Grouped report: `Docs/researches/groups/group-000986-5cab67f7ee9a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/goya/goyaP.h`
- Purpose: private Goya header defining internal topology, memory map constants, hardware capability bits, per-device private state, and function prototypes shared across Goya source files.
- Important symbols/configuration: queue/interrupt counts (`NUMBER_OF_*_QUEUES`, `NUMBER_OF_INTERRUPTS`), reserved DRAM/SRAM layout (`CPU_FW_IMAGE_ADDR`, `MMU_PAGE_TABLES_ADDR`, `SRAM_DRIVER_RES_OFFSET`, `DRAM_BASE_ADDR_USER`), VA spaces for host/device MMUs, and `HW_CAP_*` bitmasks used throughout `goya.c` as runtime initialization guards.
- Dependencies: pulls in the user ABI (`habanalabs_accel.h`), boot interface definitions, common habanalabs core declarations, and Goya-specific packet/event/fw headers.
- Integration role: acts as the local contract for the Goya driver family. `struct goya_device` holds device-private mutable state such as clock selections, current DDR BAR mapping, event counters, capability initialization bitmap, and delayed work for automatic frequency scaling.
- Risks: the address layout and compile-time assertions are tightly coupled to hardware and firmware expectations; any drift in reserved sizes or queue counts becomes a build-time or runtime break. `hw_cap_initialized` is central mutable state used as a feature gate across many code paths, so incorrect bit transitions can desynchronize init/fini/reset behavior.
- Study notes: this file is the fastest place to understand the platform’s resource partitioning. The DRAM reservation comments explain why the driver must stay within the first 512 MB, and the VA constants explain the MMU split between host space, DRAM virtual space, and CPU-accessible DMA mapping.
