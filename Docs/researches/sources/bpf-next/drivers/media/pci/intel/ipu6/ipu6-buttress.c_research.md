# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-buttress.c

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-buttress.c`
- Purpose: implements the IPU6 “buttress” control plane: CSE IPC/reset/authentication, interrupt fanout, device power transitions, firmware image mapping, TSC sync/readout, and buttress initialization.
- Important symbols: `ipu6_buttress_ipc_reset()` runs a multi-phase CSR handshake with secure firmware; `ipu6_buttress_ipc_send_bulk()` serializes commands/responses with completions and validity open/close; `ipu6_buttress_isr()` dispatches buttress IRQs to aux devices and handles CSE events; `ipu6_buttress_power()` programs frequency/QoS registers and polls power state.
- Dependencies: buttress/platform register headers, completions/mutexes, runtime PM, DMA/SG mapping helpers, and aux-driver ISR callbacks from `ipu6_bus_device`.
- Integration role: this is the shared control substrate under ISYS/PSYS, especially for power, secure-boot/authentication, firmware delivery, and interrupt demux.
- Risks: protocol-heavy code with many timeouts/retries and secure/non-secure branches; IPC reset is sensitive to exact CSR bit semantics; authentication depends on `psys->pkg_dir_dma_addr`; IRQ loop guards against interrupt storms via `BUTTRESS_MAX_CONSECUTIVE_IRQS`.
- Study notes: secure mode gates many paths; trace `ipu6_buttress_init()` to see ref-clock discovery, IRQ enable, and IPC reset; `ipu6_buttress_map_fw_image()` plus CPD/package-dir code explain firmware loading flow.
