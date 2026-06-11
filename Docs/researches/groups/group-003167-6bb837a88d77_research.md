## `sources/bpf-next/drivers/scsi/3w-xxxx.h`

- Purpose: header for the 3ware `3w-xxxx` Linux SCSI driver. It defines the firmware ABI surface: register bits, opcodes, AEN/event codes, packed command/IOCTL wire structs, queue sizing constants, and the per-adapter state block `TW_Device_Extension`.
- Important symbols/configuration:
  - `tw_aen_string[]` maps controller AEN codes to human-readable messages; sparse designated initializers imply only selected event IDs are known.
  - `tw_sense_table[][4]` translates controller/ATA error codes into SCSI sense tuples.
  - Register/control/status bit macros such as `TW_CONTROL_*`, `TW_STATUS_*`, queue register address macros, and convenience MMIO operations like `TW_SOFT_RESET(x)`.
  - Wire-format structs are packed with `#pragma pack(1)`: `TW_SG_Entry`, `TW_Command`, `TW_Ioctl`, `TW_New_Ioctl`, `TW_Passthru`, `TW_Response_Queue`.
  - Queue/limits constants drive sizing and protocol assumptions: `TW_Q_LENGTH` 256, `TW_MAX_SLOT` 32, `TW_MAX_SGL_LENGTH` 62, `TW_MAX_CMDS_PER_LUN` 254, `TW_MAX_CDB_LEN` 16.
  - `TW_Device_Extension` holds MMIO base, DMA-aligned command buffers, free/pending queues, command state machine, AEN ring, reset/ioctl synchronization, and attached SCSI host/device references.
- Dependencies:
  - Directly includes only `<linux/types.h>`, but types in `TW_Device_Extension` require surrounding driver compilation context for `struct pci_dev`, `struct scsi_cmnd`, `struct Scsi_Host`, `struct mutex`, `wait_queue_head_t`, `HZ`, and `outl`.
  - Register access macros assume x86-style port/MMIO helpers are available.
- Integration role: this file is the contract between the main driver C file(s), the controller firmware command layout, and Linux SCSI midlayer bookkeeping. Any code issuing commands or interpreting interrupts depends on these offsets and packed layouts matching hardware exactly.
- Risks:
  - `static char *tw_aen_string[]` should be effectively immutable; writable string pointers are legacy style.
  - Heavy use of packed structs, bit-manipulating macros, and fixed-size DMA layouts is ABI-sensitive; accidental field reordering or compiler/packing changes would break hardware I/O.
  - Many limits are controller-specific and easy to misuse across 6000 vs 7000 alignment differences (`TW_ALIGNMENT_6000` vs `TW_ALIGNMENT_7000`).
  - Macros perform side effects (`outl`) without sequencing protection; callers must already handle locking/ordering.
- Study notes:
  - Trace the lifecycle around `TW_Command`, `TW_Passthru`, and `TW_New_Ioctl`; they are the central firmware payloads.
  - `TW_S_*` state bits and queue arrays in `TW_Device_Extension` are the key to understanding request flow.
  - The header mixes controller generations and compatibility concerns in one place; watch for constants keyed to “6000”, “7000”, or old/new firmware comments.

## `sources/bpf-next/drivers/scsi/53c700.c`

- Purpose: main implementation of the NCR/Symbios 53c700/53c700-66 SCSI HBA driver, including host detection, DMA/script setup, queueing, interrupt handling, synchronous negotiation, reset/error handling, and sysfs exposure.
- Important symbols/configuration:
  - `NCR_700_detect()` allocates shared DMA memory for scripts/messages/slots, patches the embedded script image from `53c700_d.h`, fills `scsi_host_template` callbacks, probes chip revision, resets the chip, and registers the host.
  - `NCR_700_chip_setup()` programs hardware registers based on `hostdata` flags (`chip710`, `fast`, `differential`, `clock`, burst settings) and computes `min_period` / `sync_clock`.
  - `NCR_700_queuecommand_lck()` builds per-command SG script fragments, maps command/sense/data DMA, manages tag-negotiation state, and either starts immediately or queues internally.
  - `NCR_700_intr()` is the core ISR: reads SCSI/DMA interrupt state, handles reset/selection timeout/phase mismatch/script interrupts/reselection, resumes script execution, and drains queued slots.
  - Message/script helpers `process_message()`, `process_extended_message()`, `process_script_interrupt()`, and `process_selection()` encode the driver’s SCSI protocol engine around the scripts processor.
  - Error paths include `NCR_700_abort()` and `NCR_700_host_reset()`, plus autosense reissue logic inside `process_script_interrupt()`.
  - Device callbacks `NCR_700_sdev_init/configure/destroy`, queue depth changes, and sysfs `active_tags` expose per-target state to the SCSI midlayer/userspace.
- Dependencies:
  - Linux SCSI core (`scsi_cmnd`, `scsi_host`, SPI transport, tag APIs, EH APIs), DMA mapping APIs, raw MMIO helpers from `53c700.h`, and an external generated script image/header `53c700_d.h`.
  - Uses transport attributes via `spi_attach_transport()` and target parameters such as `spi_period`, `spi_offset`, `spi_flags`.
- Integration role: this file is the runtime engine that binds the generic Linux SCSI midlayer to the NCR 53c700 scripts hardware. The separate wrapper board drivers are expected to populate `NCR_700_Host_Parameters` and call `NCR_700_detect()` / `NCR_700_intr()`.
- Risks:
  - Highly stateful interrupt/script interplay: correctness depends on `hostdata->state`, `slot->state`, saved `resume_offset`, and exact script patching. Regressions here are likely catastrophic.
  - Uses `BUG()`/`BUG_ON()` in several paths for supposedly impossible states; malformed hardware/firmware behavior can panic the kernel.
  - Autosense handling rewrites the live CDB buffer and stores bookkeeping in bytes 6-8; subtle but fragile.
  - A comment admits a known FIXME around untagged commands on multiple-LUN devices in `NCR_700_queuecommand_lck()`.
  - Noncoherent DMA support relies on precise `dma_sync_*` placement around script/message/status buffers.
- Study notes:
  - Start with `NCR_700_detect()`, then `NCR_700_start_command()`, then `NCR_700_intr()`; that gives the main control flow.
  - Keep the invisible script labels from `53c700_d.h` in mind: many branches compare `dsp`/`dsps` against `Ent_*` and `A_*` symbols defined there.
  - Separate three layers mentally: Linux SCSI queueing, driver slot management, and chip script execution.

## `sources/bpf-next/drivers/scsi/53c700.h`

- Purpose: shared hardware/driver header for the 53c700 family. It defines register offsets, bitfields, script patch macros, host/device/slot state structs, endianness handling, and exported driver entry points.
- Important symbols/configuration:
  - Driver limits: `NCR_700_COMMAND_SLOTS_PER_HOST` 64, `NCR_700_SG_SEGMENTS` 32, `NCR_700_MAX_LUNS` 32, `NCR_700_MAX_TAGS` 16, default queue depth constants.
  - Per-device helpers in `NCR_700_Device_Parameters`: internal sense command buffer, active depth tracking, current untagged command.
  - `spi_flags()` bit packing is central: sync negotiation flags (`NCR_700_DEV_*`) and tag-negotiation state stored in bits 20-21.
  - `NCR_700_command_slot` holds SG script entries, state/magic, tag, DMA-mapped command/sense handles, resume address, and linked-list pointer.
  - `NCR_700_Host_Parameters` is the board-supplied plus runtime driver state: base MMIO, clock/burst/differential settings, endianness knobs, script/message/status/slot DMA layout, free list, negotiation state, and EH completion pointer.
  - Register definitions cover the full chip interface (`SCNTL0_REG`, `SXFER_REG`, `DSTAT_REG`, `ISTAT_REG`, `DCNTL_REG`, etc.) and clock/divider limits.
  - Script patch macros `script_patch_32`, `script_patch_32_abs`, `script_patch_ID`, `script_patch_16` update generated script words and immediately DMA-sync them.
  - MMIO accessors `NCR_700_readb/readl/writeb/writel` abstract bus and endian quirks via `bE`, `bSWAP`, `bEBus`.
- Dependencies:
  - Depends on Linux SCSI device/command types, IRQ type, `asm/io.h`, and externally defined `SCRIPT`/`A_*` arrays from the script header included by the C file.
  - Compile-time behavior changes with `CONFIG_53C700_LE_ON_BE` and `CONFIG_53C700_BE_BUS`.
- Integration role: this header is both hardware register map and the internal ABI between board wrapper drivers and `53c700.c`. Wrapper code fills the top fields of `NCR_700_Host_Parameters`; the core driver owns the rest.
- Risks:
  - Extensive bitfields in protocol structs and local RAM layouts are compiler/layout sensitive; many are not `PACKED`, so exact ABI assumptions merit scrutiny.
  - Endianness logic is nontrivial and partly compile-time, partly runtime (`force_le_on_be`); incorrect configuration would corrupt script words and register access.
  - `dma_sync_to_dev()` is invoked from macros declared here but defined as static inline helpers in the C file, so inclusion/ordering assumptions are tight.
- Study notes:
  - Treat `NCR_700_Host_Parameters` as the map of all driver state.
  - Understand `spi_flags` packing before reading negotiation code in the C file.
  - The register and script-patching macros explain most of the “magic numbers” used in the ISR and setup paths.

## `sources/bpf-next/drivers/scsi/BusLogic.c`

- Purpose: full BusLogic MultiMaster and FlashPoint SCSI host adapter driver implementation, covering PCI/ISA/EISA probing, firmware command transport, adapter configuration discovery, DMA CCB/mailbox management, command submission/completion, error recovery, `/proc` reporting, and module option parsing.
- Important symbols/configuration:
  - Driver globals: `blogic_drvr_options`, `blogic_probe_options`, `blogic_global_options`, `blogic_probeinfo_list`, and `blogic_host_list` coordinate multi-adapter discovery and runtime configuration.
  - `blogic_cmd()` is the low-level firmware command engine for MultiMaster adapters, handling opcode/parameter/reply exchange, timeouts, interrupt interactions, and command-invalid recovery.
  - Probe pipeline:
    - `blogic_init_mm_probeinfo()` and `blogic_init_fp_probeinfo()` enumerate PCI devices and build ordered probe candidates.
    - `blogic_probe()`, `blogic_hwreset()`, `blogic_checkadapter()`, `blogic_rdconfig()`, `blogic_reportconfig()`, `blogic_getres()`, `blogic_create_initccbs()`, `blogic_initadapter()`, `blogic_inquiry()` perform staged validation and setup.
  - DMA/runtime structures:
    - CCB allocation groups via `blogic_init_ccbs()`, `blogic_create_addlccbs()`, `blogic_alloc_ccb()`, `blogic_dealloc_ccb()`.
    - MultiMaster mailbox ring setup in `blogic_initadapter()` and command dispatch through `blogic_write_outbox()`.
    - FlashPoint path is delegated to `FlashPoint.c` / SCCB manager callbacks.
  - Command path:
    - `blogic_qcmd_lck()` builds CCBs, maps SG/sense DMA, tracks per-target stats and tag activation, then hands work to mailboxes or FlashPoint firmware.
    - `blogic_inthandler()`, `blogic_scan_inbox()`, and `blogic_process_ccbs()` translate completions into SCSI results and `scsi_done()`.
  - Reset and policy:
    - `blogic_hostreset()` and `blogic_resetadapter()` implement adapter reset/reinit.
    - `blogic_sdev_configure()` applies per-target queue depth and may grow CCB allocation.
    - `blogic_diskparam()` exposes BIOS geometry behavior, including partition-table overrides.
    - `blogic_parseopts()` parses module/kernel options for probe order, queue depths, tag queue policy, settle time, and tracing.
- Dependencies:
  - Linux SCSI midlayer, PCI, DMA mapping, legacy port I/O, `/proc`, MSDOS partition helpers, and the bundled `FlashPoint.c`.
  - Structure and opcode definitions come from `BusLogic.h`.
- Integration role: this is a self-contained legacy HBA driver bridging BusLogic firmware protocols to the Linux SCSI core. It supports two backend implementations: native MultiMaster mailbox firmware and FlashPoint SCCB-manager calls, selected at probe time.
- Risks:
  - Includes `FlashPoint.c` directly, so compilation/integration is unusually tight.
  - Many operations assume 32-bit DMA addresses (`dma_set_mask(...32)`, casts to `u32` for CCB/mailbox fields); this is deliberate but constraining.
  - `blogic_inbox_to_ccb()` linearly scans all CCBs to resolve DMA handles; simple but potentially costly and brittle if list corruption occurs.
  - Some legacy assumptions are called out in comments: shared-IRQ deadlock avoidance, timeout-driven recovery, old firmware quirks, and large option parser surface.
  - The abort handler is compiled out with `#if 0`, leaving host reset as the visible EH path in this subset.
- Study notes:
  - Read in pipeline order: probe/config (`blogic_init*`, `blogic_rdconfig`) -> runtime resources (`blogic_initadapter`, CCBs) -> I/O path (`blogic_qcmd_lck`, `blogic_inthandler`, `blogic_process_ccbs`).
  - Distinguish MultiMaster mailbox semantics from FlashPoint callback-driven semantics; the file interleaves both.
  - `/proc` stats and logging functions are helpful for understanding the driver’s intended operational model and failure taxonomy.

## `sources/bpf-next/drivers/scsi/BusLogic.h`

- Purpose: shared definition header for the BusLogic driver. It captures firmware register layout, command opcodes, mailbox/CCB wire formats, driver configuration structures, adapter runtime state, logging helpers, and inline hardware accessors.
- Important symbols/configuration:
  - Driver-wide limits: `BLOGIC_MAX_ADAPTERS` 16, `BLOGIC_MAXDEV` 16, `BLOGIC_SG_LIMIT` 128, `BLOGIC_MAX_TAG_DEPTH` 64, `BLOGIC_MAX_MAILBOX` 211, `BLOGIC_CCB_GRP_ALLOCSIZE` 7.
  - Logging infrastructure uses `blogic_msglevelmap[]` and macros `blogic_announce/info/notice/warn/err`.
  - Adapter typing and bus typing are encoded by `enum blogic_adapter_type`, `enum blogic_adapter_bus_type`, helper arrays like `blogic_adapter_addr_count[]` and `blogic_adater_bus_types[]`.
  - Firmware-facing unions/structs define raw interface ABI:
    - I/O registers: `blogic_cntrl_reg`, `blogic_stat_reg`, `blogic_int_reg`, `blogic_geo_reg`.
    - Command/response formats: `blogic_board_id`, `blogic_config`, `blogic_setup_info`, `blogic_ext_setup`, `blogic_adapter_info`, `blogic_autoscsi`, `blogic_fetch_localram`.
    - Mailboxes and CCBs: `blogic_outbox`, `blogic_inbox`, `blogic_ccb`, `blogic_sg_seg`.
  - `struct blogic_adapter` is the central runtime state object: bus addresses, capabilities, queue depths, option state, CCB/mailbox lists, per-target flags/stats, reset timestamps, message buffer, and FlashPoint handle/info.
  - Inline port I/O helpers `blogic_busreset()`, `blogic_intreset()`, `blogic_softreset()`, `blogic_hardreset()`, `blogic_rdstatus()`, `blogic_execmbox()` abstract the legacy hardware interface.
  - Utility helpers `virt_to_32bit_virt()`, `blogic_inc_count()`, `blogic_addcount()`, `blogic_incszbucket()` support statistics and 32-bit firmware ABI adaptation.
- Dependencies:
  - Uses PCI, SCSI, Linux kernel types, port I/O (`inb/outb`), and conditionally FlashPoint-specific fields under `CONFIG_SCSI_FLASHPOINT`.
  - Function prototypes at the end couple tightly to `BusLogic.c`.
- Integration role: this header defines both the hardware protocol and the driver’s in-memory model. `BusLogic.c` consumes it almost everywhere, and `FlashPoint.c` interoperability depends on the shared `blogic_ccb` / `fpoint_info` layout.
- Risks:
  - Many packed/bitfield structs model firmware bytes directly; layout correctness is critical and architecture-sensitive.
  - Several global arrays (`blogic_msglevelmap`, `blogic_adapter_busnames`, `blogic_adater_bus_types`) are writable `static char *`/`static ...[]` legacy definitions.
  - `blogic_ccb` blends firmware-defined bytes, FlashPoint-private payload, and Linux driver state in one struct; any size/layout drift is dangerous.
  - `virt_to_32bit_virt()` and multiple `u32` address fields reinforce the 32-bit address contract; misuse on unsupported DMA topologies would fail.
- Study notes:
  - `struct blogic_ccb` and `struct blogic_adapter` are the two most important types for understanding runtime flow.
  - The opcodes and reply structs explain nearly all `blogic_cmd()` traffic in the C file.
  - The compile-time `CONFIG_SCSI_FLASHPOINT` split materially changes semantics; keep both branches in mind while reading the implementation.
