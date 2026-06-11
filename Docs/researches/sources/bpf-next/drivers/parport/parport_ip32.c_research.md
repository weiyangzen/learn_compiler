# Research: sources/bpf-next/drivers/parport/parport_ip32.c

Source group: `group-002944-94c11ed5645f`
Grouped report: `Docs/researches/groups/group-002944-94c11ed5645f_research.md`

## `sources/bpf-next/drivers/parport/parport_ip32.c`
- Purpose: SGI IP32/O2 built-in parallel-port driver for a memory-mapped TL16PIR552-like controller, implementing SPP/PS2 plus hardware EPP and FIFO-backed SPP/ECP paths, with optional DMA.
- Important symbols/config: module params `features` and `verbose_probing` gate IRQ/DMA/SPP/EPP/ECP enablement. Key state lives in `struct parport_ip32_private` and global `parport_ip32_dma`; register semantics are encoded by `DSR_*`, `DCR_*`, `CNFGA/B_*`, and `ECR_*`. `parport_ip32_probe_port()` builds the port, probes ECR/FIFO support, requests IRQ/DMA, then replaces default IEEE1284 ops with hardware-specific ones when supported.
- Dependencies/integration: tied to SGI MACE/IP32 MMIO (`mace->isa.parallel`, `mace->isa.ecp1284`, MACE IRQ constants), generic parport core APIs, DMA mapping APIs, and IEEE1284 helpers. Register layout is derived by `parport_ip32_make_isa_registers()` using `regshift = 8`, matching the replicated register spacing on this hardware.
- Risks/study notes: ECP support is explicitly incomplete (`ecp_read_data` and `ecp_write_addr` are FIXME); DMA only supports `DMA_TO_DEVICE` and uses `BUG_ON(dir != DMA_TO_DEVICE)`. Several static globals (`this_port`, `parport_ip32_dma`, sticky warning flags) make the implementation intentionally single-port and stateful.
