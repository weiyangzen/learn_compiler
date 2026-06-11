# Research: sources/bpf-next/drivers/media/pci/cx88/cx88-mpeg.c

Source group: `group-002163-4840cc842886`
Grouped report: `Docs/researches/groups/group-002163-4840cc842886_research.md`

## `sources/bpf-next/drivers/media/pci/cx88/cx88-mpeg.c`
Purpose: PCI function #2 “driver manager” for transport-stream DMA and subdriver arbitration between cx88 DVB and blackbird MPEG encoder drivers.

Important symbols/configuration: module param `debug`; async autoload helpers `request_modules()/flush_request_modules()`; DMA path `cx8802_start_dma()`, `cx8802_stop_dma()`, `cx8802_buf_prepare()`, `cx8802_buf_queue()`, `cx8802_cancel_buffers()`; IRQ path `cx8802_mpeg_irq()` / `cx8802_irq()`; shared-driver framework `cx8802_register_driver()`, `cx8802_unregister_driver()`, `cx8802_request_acquire()/release()`.

Dependencies: cx88 core/shared SRAM helpers, vb2 SG DMA, PCI/IRQ APIs, workqueues, subdrivers identified by `CX88_MPEG_DVB` and `CX88_MPEG_BLACKBIRD`. Uses TS registers such as `MO_TS_*`, `TS_GEN_CNTRL`, `TS_HW_SOP_CNTRL`, `MO_PINMUX_IO`.

Integration role: owns the 8802 PCI device, exposes DMA queue primitives to subdrivers, serializes hardware ownership through `core->active_type_id` and `active_ref`, and restarts active DMA on resume.

Risks: many board-specific TS register sequences are hardcoded magic values; `cx8802_register_driver()` appears to assign fields into `drv` before `memcpy(driver, drv, ...)`, which is subtle and easy to misuse; IRQ loop hard-disables masks after repeated interrupts; hardware sharing is reference-count based and assumes balanced acquire/release by subdrivers.

Study notes: this file is infrastructure, not a full DVB/encoder implementation. The key conceptual split is manager vs per-function subdriver.
