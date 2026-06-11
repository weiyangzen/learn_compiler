# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys.c

Source group: `group-003338-2eb20bddb025`
Grouped report: `Docs/researches/groups/group-003338-2eb20bddb025_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys.c`
- Purpose: top-level ISYS auxiliary driver: probe/remove, media-device registration, async sensor binding, power management, firmware message pool management, and ISR handling.
- Important symbols: `isys_register_devices()` wires media device, video devices, CSI-2 subdevs, media links, and async notifier; `ipu7_get_fw_msg_buf()`/`ipu7_put_fw_msg_buf()` manage DMA-backed firmware message buffers; `isys_isr()` and `isys_isr_one()` process both CSI legacy IRQs and firmware-to-software response IRQs.
- Dependencies: auxiliary bus, V4L2 async/media frameworks, ipu-bridge sensor discovery, MMU/FW/DMA subsystems, CSI-2/video modules, and platform register maps.
- Integration role: this is the subsystem orchestrator. It owns stream tables, powers hardware, registers nodes/subdevs, and routes IRQs into either CSI error/SOF/EOF handling or firmware response completion.
- Risks: `isys_notifier_bound()` ignores the return value of `isys_complete_ext_device_registration()` and still registers subdev nodes; ISR loops depend on `isys_isr_one()` returning `0`/`1` in a non-obvious inverted convention; firmware message buffer recycling uses pointer arithmetic via `container_of` on union members and must stay ABI-stable.
- Study notes: two SOF/EOF paths coexist. Firmware emits `FRAME_SOF/EOF`, but legacy CSI sync IRQs can also trigger stream events; `legacy_irq_mask` differs for IPU7 vs non-IPU7 hardware generations.
