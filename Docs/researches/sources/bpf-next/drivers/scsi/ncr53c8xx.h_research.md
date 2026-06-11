# Research: sources/bpf-next/drivers/scsi/ncr53c8xx.h

Source group: `group-003248-249684fd63c1`
Grouped report: `Docs/researches/groups/group-003248-249684fd63c1_research.md`

## `sources/bpf-next/drivers/scsi/ncr53c8xx.h`
- Purpose: shared hardware/ABI header for the driver. It defines build-time defaults, transport/queue sizing, endian/MMIO accessors, the NCR register map, SCRIPTS instruction encoding macros, chip feature flags, and attach-time data structures shared with bus-probe code.
- Configuration macros drive most runtime defaults: `SCSI_NCR_BOOT_COMMAND_LINE_SUPPORT`, `SCSI_NCR_DEBUG_INFO_SUPPORT`, `SCSI_NCR_MAX_TAGS`, `SCSI_NCR_SETUP_DEFAULT_TAGS`, `CONFIG_SCSI_NCR53C8XX_SYNC` -> `SCSI_NCR_SETUP_DEFAULT_SYNC`, disconnection/parity defaults, settle time, scatter depth, host queue sizing, and timer interval.
- `struct ncr_driver_setup` is the contract between config/boot parsing and runtime behavior. The `SCSI_NCR_DRIVER_SETUP` and `SCSI_NCR_DRIVER_SAFE_SETUP` initializers define the normal and fail-safe parameter sets used by `ncr53c8xx.c`.
- Hardware description is concentrated in `struct ncr_reg`, a dense MMIO register layout with bit definitions for controller state, DMA/script control, interrupts, FIFO state, and chip-specific capabilities. This layout is ABI-critical because the C file computes register bus addresses with `offsetof(struct ncr_reg, ...)`.
- Endianness and lane-routing support are a major theme. `ncr_offb/ncr_offw`, `cpu_to_scr/scr_to_cpu`, and `IN*/OUT*` macros abstract host-vs-controller byte ordering and special big-endian routing rules; incorrect use would corrupt register access or script patching.
- `OUTL_DSP()` and `OUTONB_STD()` add explicit memory barriers before restarting the SCRIPTS engine or resuming DMA, showing that device-visible ordering is part of the interface contract.
- `struct ncr_chip` captures per-chip capabilities and limits. Feature bits such as `FE_WIDE`, `FE_ULTRA`, `FE_PFEN`, `FE_RAM`, `FE_DIFF`, `FE_EHP`, `FE_MUX`, and `FE_EA` are consumed heavily in the C file to choose scripts, burst settings, LED support, clock behavior, and negotiation limits.
- The SCRIPTS ISA is encoded here: phase constants (`SCR_DATA_IN`, `SCR_MSG_OUT`, etc.), move/select/copy/jump macros, condition encodings (`WHEN`, `IF`, `DATA`, `MASK`), and small ABI structs (`struct scr_tblmove`, `struct scr_tblsel`). This is the binary-tooling layer that lets C construct microprograms for the NCR engine.
- Integration structs `struct ncr_slot`, `struct ncr_device`, and `struct ncr_cmd_priv` form the boundary with platform/bus discovery and the SCSI midlayer. `ncr_attach()` consumes `ncr_device`; per-command private storage tracks whether DMA mappings must be undone.
- Dependencies: Linux SCSI host definitions (`scsi_host.h`), architecture I/O access primitives, endian conversion helpers, and platform Kconfig symbols referenced through `CONFIG_SCSI_NCR53C8XX_*`.
- Risks/study notes: this header is not just declarations; it defines the device programming model. Small changes to register offsets, script opcodes, queue constants, or endian macros can silently break DMA/script execution. `SCSI_NCR_MAX_TAGS` is clamped here up to 256, while the C file later hard-limits active tags to 64 for alignment/script reasons, so effective limits must be traced across both files.
