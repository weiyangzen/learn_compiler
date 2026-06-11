# Research: sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpu.c

Source group: `group-002185-a4de3cbe201c`
Grouped report: `Docs/researches/groups/group-002185-a4de3cbe201c_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpu.c`
- Platform driver for the Wave5 VPU block: probes MMIO/IRQ/clocks/resets, registers V4L2 devices, loads firmware, and drives IRQ or polling-based completion dispatch.
- Key symbols: `struct wave5_match_data`, `wave5_vpu_wait_interrupt()`, `wave5_vpu_handle_irq()`, `wave5_vpu_irq_thread()`, `wave5_vpu_load_firmware()`, `wave5_vpu_probe()`, `wave5_vpu_remove()`, runtime PM callbacks.
- Dependencies: platform driver core, firmware loader, bulk clocks, resets, V4L2 registration, VDI register access, encoder/decoder registration entry points.
- Integration role: owns global `struct vpu_device`, instance list, IRQ work/polling thread, and product-specific match data (`ti,j721s2-wave521c` with both encode/decode enabled).
- Visible risks: cleanup labels are delicate and mixed between IRQ/polling cases; runtime resume calls `wave5_vpu_sleep_wake(..., false, ...)` before clock enable, which is order-sensitive; probe registers encoder/decoder devices before firmware load, so user-visible nodes exist briefly before firmware init succeeds.
- Study notes: IRQ path is two-stage: hard IRQ acknowledges hardware and queues per-instance status into kfifo, threaded/poll worker invokes `inst->ops->finish_process`.
