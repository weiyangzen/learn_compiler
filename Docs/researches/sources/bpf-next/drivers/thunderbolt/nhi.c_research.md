# Research: sources/bpf-next/drivers/thunderbolt/nhi.c

Source group: `group-003369-61f6cca99af7`
Grouped report: `Docs/researches/groups/group-003369-61f6cca99af7_research.md`

## `sources/bpf-next/drivers/thunderbolt/nhi.c`
- Purpose: PCI driver for the Native Host Interface, including DMA ring management, interrupt handling, mailbox commands, PM hooks, and CM selection/startup.
- Important symbols/config:
  - Ring infrastructure:
    - `struct ring_desc` layout is consumed from `nhi_regs.h`.
    - `tb_ring_alloc_tx()`, `tb_ring_alloc_rx()`, `tb_ring_start()`, `tb_ring_stop()`, `tb_ring_free()`, `__tb_ring_enqueue()`, `tb_ring_poll()`, `tb_ring_poll_complete()`.
    - `ring_work()` advances descriptors and invokes frame callbacks.
  - Interrupt handling:
    - MSI-X per-ring path via `ring_request_msix()` / `ring_msix()`.
    - Single MSI fallback via `nhi_interrupt_work()` scanning notify bitmaps.
    - Quirks `QUIRK_AUTO_CLEAR_INT` and `QUIRK_E2E` adjust interrupt clearing and E2E flow control behavior.
  - Mailbox helpers: `nhi_mailbox_cmd()` and `nhi_mailbox_mode()`.
  - Probe/startup: `nhi_probe()` maps BAR0, detects hop count, checks quirks/IOMMU, optionally resets host router, initializes IRQs, DMA mask, selects CM (`icm_probe()` or `tb_probe()`), adds the domain, and enables runtime PM.
  - PM/shutdown: suspend/resume/noirq, runtime PM, and `nhi_shutdown()`.
- Dependencies: PCI core, DMA API, PM runtime, `tb_domain_*`, `icm_probe`, ACPI-native detection, `nhi_regs.h`, device properties (`IMR_VALID`, `WAKE_SUPPORTED`).
- Integration role: this is the hardware entrypoint of the subsystem. All control traffic, DMA rings, and CM startup flow through here.
- Risks:
  - Ring lifecycle has tight ordering requirements: stop before free, no callback-time free/stop, and no concurrent start/stop.
  - `tb_nvm_write_data()` callers ultimately depend on the DMA ring and interrupt stack behaving correctly under suspend/runtime PM.
  - Host reset is module-param controlled and may affect topology bring-up assumptions.
  - The IOMMU protection heuristic is explicitly approximate; it infers platform protection from any qualifying external-facing port on the segment.
- Study notes: if you need the data plane, start with ring allocation/start/interrupt/stop; if you need lifecycle, start with `nhi_probe()` and PM ops.
