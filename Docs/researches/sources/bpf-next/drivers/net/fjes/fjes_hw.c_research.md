# Research: sources/bpf-next/drivers/net/fjes/fjes_hw.c

Source group: `group-002680-96c9e09a49b1`
Grouped report: `Docs/researches/groups/group-002680-96c9e09a49b1_research.md`

## `sources/bpf-next/drivers/net/fjes/fjes_hw.c`
- Purpose: Low-level hardware/resource management for the Extended Socket device: MMIO mapping, reset, command buffers, endpoint buffer allocation, share/unshare requests, interrupt generation, zoning updates, and debug trace mode.
- Important symbols/config: `fjes_support_mtu`, `fjes_hw_init/exit/reset`, `fjes_hw_setup`, `fjes_hw_request_info`, `fjes_hw_register_buff_addr`, `fjes_hw_unregister_buff_addr`, `fjes_hw_raise_interrupt`, EP buffer helpers, and async workers `fjes_hw_update_zone_task` / `fjes_hw_epstop_task`.
- Dependencies: Heavily uses `fjes_regs.h` MMIO definitions, request/response structures from `fjes_hw.h`, vmalloc/page translation helpers, and tracepoints from `fjes_trace.h`.
- Integration role: This is the transport/control backend used by `fjes_main.c`. It owns the memory/register contract with the device and exposes a higher-level API for endpoint sharing and packet ring operations.
- Risks:
  - Uses `__pa()` on `kzalloc`’d command/shared buffers and page-walks `vmalloc` endpoint buffers manually; this assumes the device accepts raw physical addresses and that memory type/contiguity constraints are satisfied page-by-page.
  - `fjes_hw_init()` calls `fjes_hw_setup()` and then unconditionally allocates the trace buffer without checking setup failure before continuing to use `hw`.
  - Many control operations poll with multi-second `msleep()` loops; failures trigger forced interface close/reset rather than fine-grained recovery.
  - Endpoint status and zone transitions are updated across workqueues with mixed mutex/spinlock/bit operations, making races a central maintenance risk.
- Study notes: The core protocol is: request zoning info, allocate per-peer TX/RX buffers, register buffer physical addresses with the device, exchange interrupts, and eventually unshare/stop via workqueue-mediated handshakes.
