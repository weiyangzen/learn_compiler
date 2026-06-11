# Research: sources/bpf-next/drivers/scsi/pcmcia/nsp_cs.c

Source group: `group-003249-2d78470b38af`
Grouped report: `Docs/researches/groups/group-003249-2d78470b38af_research.md`

## `sources/bpf-next/drivers/scsi/pcmcia/nsp_cs.c`
- **Purpose:** Full 16-bit PCMCIA NinjaSCSI-3 / NinjaSCSI-32Bi driver. It implements card configuration, host registration, selection/arbitration, synchronous negotiation, PIO/MMIO FIFO data paths, interrupt sequencing, reset handling, and proc-style info.
- **Important symbols/config:** Module params `nsp_burst_mode` and `free_ports`; host template `nsp_driver_template`; global glue `nsp_data_base`; hardware flow in `nsphw_init`, `nsphw_start_selection`, `nspintr`, `nsp_pio_read`, `nsp_pio_write`, `nsp_nexus`, `nsp_analyze_sdtr`, and PCMCIA lifecycle functions `nsp_cs_probe/config/release/suspend/resume`.
- **Dependencies/integration:** Uses `nsp_cs.h` for register/state definitions, `nsp_io.h` for accessors, `nsp_message.c` for message phases, and optional `nsp_debug.c`. Integrates directly with PCMCIA socket services and the SCSI midlayer.
- **Risks:** `nsp_data_base` is global mutable state used as probe/detect glue, which looks unsafe for multiple simultaneous adapters. Data transfer uses direct CPU access (`sg_virt`, PIO/MMIO) with no DMA mapping layer. `free_ports` can intentionally release claimed I/O regions while the driver still uses them. The driver is heavily polling/timing-driven, with several “quirk” comments acknowledging hardware oddities.
- **Study notes:** The runtime model is older and more manual than `nsp32`: command-private `struct scsi_pointer` state is mutated phase by phase, and message/PIO flows are tightly interleaved with IRQ handling.
