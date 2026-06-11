# Research: sources/bpf-next/drivers/ata/sata_qstor.c

Source group: `group-001050-72b93dd8976f`
Grouped report: `Docs/researches/groups/group-001050-72b93dd8976f_research.md`

## `sources/bpf-next/drivers/ata/sata_qstor.c`
- Purpose: libata driver for Pacific Digital QStor 4-port SATA hardware. It supports classic MMIO/SFF operation plus a controller-specific packet mode for DMA commands.
- Important symbols/configuration: the driver centers on `qs_port_priv`, which stores a coherent packet/PRD buffer and the current channel mode (`qs_state_mmio` vs `qs_state_pkt`). Register offsets describe a per-channel 0x4000-byte layout with global interrupt/reset registers and per-channel packet FIFOs/control registers.
- Data path: DMA commands are transformed by `qs_qc_prep()` into a packet containing a host control block, device control block, FIS, and a PRD area populated by `qs_fill_sg()`. `qs_qc_issue()` switches the port into packet mode for DMA and kicks execution through `qs_packet_start()`. Non-DMA commands remain in SFF/MMIO mode and use standard libata issue paths.
- Interrupt/error handling: interrupt service splits into packet-mode FIFO consumption (`qs_intr_pkt()`) and MMIO/SFF handling (`qs_intr_mmio()`). Packet completions return host/device status words from a status FIFO; `qs_do_or_die()` maps ATA status to libata completion/abort/freeze behavior. The code explicitly tolerates spurious interrupts during mode transitions by acknowledging status even without an active qc.
- Reset/probe/integration role: `qs_host_init()` globally resets the chip, resets each channel, enables PHYs, programs FIFO thresholds, and enables host interrupts. `qs_port_start()` allocates the per-port packet/PRD buffer and programs the CPB base address. `qs_ata_init_one()` maps BAR4, sets DMA masks based on hardware-reported 32/64-bit capability, initializes per-port MMIO/SCR windows, and activates the host.
- Dependencies: uses libata SFF helpers, PCI managed resource helpers, and DMA APIs. SCR registers are spaced by 8 bytes rather than 4, which is controller-specific and visible in `qs_scr_read()` / `qs_scr_write()`.
- Risks/study notes: mode switching is the key concept here; many helpers force register mode before reset/EH, and packet completions are only valid when `pp->state == qs_state_pkt`. SG packing writes 64-bit addresses and 32-bit lengths directly into the packet tail; any format mismatch would corrupt DMA. ATAPI DMA is completely unsupported, simplifying the driver but narrowing test coverage.
