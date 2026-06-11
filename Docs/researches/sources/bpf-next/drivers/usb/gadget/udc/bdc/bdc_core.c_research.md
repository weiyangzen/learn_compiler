# Research: sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_core.c

Source group: `group-003423-c0a6aeb18bf6`
Grouped report: `Docs/researches/groups/group-003423-c0a6aeb18bf6_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_core.c`
- Purpose: hardware bring-up/teardown, memory allocation, PHY/clock handling, suspend/resume, and platform-driver probe/remove for the BDC controller.
- Important symbols: controller state transitions `bdc_stop/reset/run`; memory lifecycle `scratchpad_setup`, `setup_srr`, `bdc_mem_alloc/init/free`, `bdc_reinit`; platform entry points `bdc_probe/remove`; PM hooks `bdc_suspend/resume`.
- Dependencies: platform/MMIO/DMA/PHY/clk/of APIs, plus `bdc_udc_init/exit` for gadget registration.
- Integration role: probe maps registers, counts PHYs, selects DMA mask based on `BDC_P64`, initializes controller memory and hardware, then hands off to the gadget-facing UDC layer.
- Risks: reinit paths are central to disconnect/reset recovery; state is partly preserved across resume depending on `gadget.speed`; memory allocation and hardware init are tightly coupled, so partial-failure cleanup correctness matters.
- Study notes: this file owns global controller lifetime; endpoint-level behavior lives elsewhere. Understand `bdc_mem_init(reinit)` because it decides what is reset only once versus on controller recovery.
