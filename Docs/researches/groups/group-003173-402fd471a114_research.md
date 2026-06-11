## `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_inline.h`
- Purpose: small OS-shared inline helpers for the AIC79xx driver, mostly mode bookkeeping, SG sizing, and SCB sense-buffer accessors.
- Important symbols: `ahd_name()` exposes `ahd->name`; `ahd_known_modes()`, `ahd_build_mode_state()`, `ahd_extract_mode_state()` cache/pack source and destination sequencer modes; `ahd_sg_size()` selects `struct ahd_dma64_seg` vs `struct ahd_dma_seg` from `AHD_64BIT_ADDRESSING`; `ahd_get_sense_buf()` and `ahd_get_sense_bufaddr()` return SCB-owned autosense storage.
- Dependencies: relies on `struct ahd_softc`, `struct scb`, mode bit macros like `SRC_MODE_SHIFT`, `DST_MODE_SHIFT`, `SRC_MODE`, `DST_MODE`, and SG/sense types defined elsewhere.
- Integration role: this header is the thin bridge used by Linux OSM code and likely core sequencer code to avoid function-call overhead in hot paths like command submission and completion.
- Risks: mode helpers trust callers to provide valid enum values and masks; `ahd_sg_size()` hardwires layout selection to a flag, so flag/segment-type mismatch would corrupt DMA descriptors.
- Study notes: read this together with the core `ahd_set_modes`/`ahd_save_modes` implementations and SG descriptor definitions to understand how per-command DMA state is encoded.

## `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_osm.c`
- Purpose: main Linux OSM layer for AIC79xx: module params, SCSI host registration, command submission/completion, error recovery, DMA shims, transport negotiation hooks, and module init/exit.
- Important symbols/configuration: module params such as `aic79xx_no_reset`, `aic79xx_extended`, `aic79xx_pci_parity`, `aic79xx_allow_memio`, `aic79xx_seltime`, `aic79xx_periodic_otag`, `aic79xx_slowcrc`; per-target queue-depth tables `aic79xx_tag_info`; IOCELL tuning in `aic79xx_iocell_info`; `aic79xx_driver_template`; boot-param parser `aic79xx_setup()`.
- Command path: `ahd_linux_queue_lck()` calls `ahd_linux_run_command()`, which maps Linux scatterlists with `scsi_dma_map()`, allocates an SCB via `ahd_get_scb()`, fills `hardware_scb`, builds SGs with `ahd_sg_setup()`, updates per-device queue accounting, and queues through `ahd_queue_scb()`.
- Completion/error path: `ahd_done()` removes the SCB from `pending_scbs`, updates queue depth counters, unmaps DMA, translates transport/sense outcomes, and finishes via `ahd_linux_queue_cmd_complete()`; recovery paths are `ahd_linux_abort()`, `ahd_linux_dev_reset()`, and `ahd_linux_bus_reset()`.
- Dependencies: deep coupling to Linux SCSI midlayer (`Scsi_Host`, `scsi_target`, SPI transport helpers), Linux DMA/PCI APIs, and core adapter functions such as `ahd_reset_channel`, `ahd_fetch_transinfo`, `ahd_set_syncrate`, `ahd_search_qinfifo`, `ahd_pause_and_flushwork`.
- Integration role: this is the dominant glue layer translating between Linux SCSI semantics and the shared Adaptec core; `ahd_linux_init()` also attaches the SPI transport template and delegates PCI discovery to `ahd_linux_pci_init()`.
- Risks: recovery code is stateful and timing-sensitive (`wait_for_completion_timeout`, pause/unpause, QINFIFO surgery); queue-depth adaptation can underflow/overconstrain `openings` if device/core state diverges; DMA tag/map helpers are intentionally minimal and assume init-time usage for some paths.
- Study notes: follow three threads in order: `ahd_linux_register_host()`, `ahd_linux_run_command()`, and `ahd_done()`. Then read `aic79xx_setup()` and the SPI `.set_*` handlers to understand runtime tuning.

## `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_osm.h`
- Purpose: Linux-specific public header for the AIC79xx OSM layer, defining bus-space/DMA shims, platform data, per-device queue state, locking helpers, transaction-status wrappers, and Linux-facing prototypes.
- Important symbols: `bus_space_tag_t`/`bus_space_handle_t`; `struct ahd_linux_dma_tag`; `struct ahd_linux_device` with `active`, `openings`, `maxtags`, queue-full adaptation counters, and periodic ordered-tag tracking; `struct ahd_platform_data` with `spin_lock`, `eh_done`, `host`, IRQ, and target table.
- Configuration/macros: `AIC79XX_DRIVER_VERSION`, `AHD_NSEG`, debug gating via `CONFIG_AIC79XX_DEBUG_*`, `bootverbose` alias, DMA sync flag constants, PCI register constants, and inlined lock/status helpers.
- Dependencies: pulls in Linux kernel headers, Linux SCSI SPI transport headers, and shared core headers `cam.h`, `queue.h`, `scsi_message.h`, `scsi_iu.h`, `aiclib.h`, then `aic79xx.h`.
- Integration role: establishes the ABI between the shared core and Linux OSM code: the core stores Linux-owned objects in `platform_data` and `scb_platform_data`, while Linux completion code uses the inline wrappers to read/write CAM-style status into `struct scsi_cmnd`.
- Risks: many wrappers assume `scb->io_ctx` is valid; several helpers encode Linux policy rather than hardware facts, for example autosense always enabled and `ahd_platform_abort_scbs()` exposed even though the visible implementation is a stub.
- Study notes: use this header as the map for OSM/core ownership boundaries. `struct ahd_linux_device` is especially important for understanding queue management in `aic79xx_osm.c`.

## `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_osm_pci.c`
- Purpose: Linux PCI driver glue for U320 AIC79xx adapters: PCI ID matching, probe/remove, suspend/resume, BAR reservation, register mapping, and IRQ registration.
- Important symbols: `ahd_linux_pci_id_table`; `ahd_linux_pci_dev_probe()` allocates `ahd_softc`, enables the device, sets DMA mask/addressing flags, calls `ahd_pci_config()`, and registers the SCSI host; `ahd_pci_map_registers()` prefers MMIO then falls back to PIO; `ahd_pci_map_int()` requests a shared IRQ.
- Dependencies: Linux PCI core, PM ops, `aic79xx_pci.h` ID macros, shared PCI-core functions such as `ahd_find_pci_device()`, `ahd_pci_config()`, `ahd_pci_test_register_access()`, `ahd_suspend()/resume()`, and Linux ISR `ahd_linux_isr`.
- Integration role: this file is the Linux-facing entry point from PCI enumeration into the portable AIC79xx core; it decides resource mapping mode and hands the initialized controller to `ahd_linux_register_host()`.
- Risks: BAR handling depends on legacy assumptions, especially the comment about BAR index `3` for the second I/O region on 64-bit BAR layouts; MMIO fallback path must cleanly unwind reservations or later removal can mis-handle resources.
- Study notes: read probe flow alongside `aic79xx_pci.c`; this file owns OS resource acquisition, while `aic79xx_pci.c` owns chip-specific setup and validation.

## `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_pci.c`
- Purpose: portable PCI/chip-specific configuration for AIC7901/AIC7901A/AIC7902 devices: identity matching, silicon revision gating, bug/feature flag setup, SEEPROM/VPD loading, termination control, PCI error handling, and reset-time initialization.
- Important symbols: `ahd_pci_ident_table`; `ahd_find_pci_device()` composes a 64-bit ID and masks HostRAID/IROC bits; `ahd_pci_config()` drives the full attach sequence; `ahd_pci_test_register_access()` validates register mapping; `ahd_check_extport()` loads VPD/SEEPROM or SCB fallback config; `ahd_configure_termination()` programs flexport termination.
- Chip revision logic: `ahd_aic790X_setup()` rejects very old revisions, derives channel from PCI function, then sets extensive `bugs`/`features` depending on pre-B0 vs B+ silicon, including RTI/new IO-cell options/SLOWCRC support.
- Dependencies: `aic79xx_osm.h` and `aic79xx_pci.h`, plus many core routines for EEPROM, VPD parsing, reset/init, flexport access, and negotiation/state setup.
- Integration role: this is the middle layer between Linux PCI discovery and the generic AIC79xx core. It decides whether the part is PCI or PCI-X, enables DAC/high-address DMA, loads persistent board config, and installs `ahd_pci_intr` as the bus-specific interrupt handler.
- Risks: heavy reliance on board EEPROM or scratch-SCB fallback means bad NVRAM can materially alter behavior; silicon workaround flags are revision-sensitive and easy to regress; register-test and PCI error-clear logic pause/unpause the chip and touch multiple modes, so ordering matters.
- Study notes: the high-value path is `ahd_pci_config()`. Then inspect `ahd_aic790X_setup()` for revision-specific behavior and `ahd_check_extport()` for persistence/termination policy.

## `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_pci.h`
- Purpose: constant definitions for 64-bit PCI/subsystem IDs and masks used to match supported AIC79xx devices.
- Important symbols: mask constants `ID_ALL_MASK`, `ID_ALL_IROC_MASK`, `ID_DEV_VENDOR_MASK`, `ID_9005_GENERIC_MASK`; device IDs for generic chips (`ID_AIC7901`, `ID_AIC7901A`, `ID_AIC7902`) and branded boards like `ID_AHA_29320*` and `ID_AHA_39320*`.
- Dependencies: consumed by both Linux PCI glue and portable PCI configuration code; no functions or structs beyond macro values.
- Integration role: provides the stable ID vocabulary used by `ahd_linux_pci_id_table` and `ahd_pci_ident_table`.
- Risks: wrong masks would overmatch OEM variants or miss devices entirely; since generic IDs intentionally mask some fields, collisions are possible if future devices reuse those encodings.
- Study notes: compare these IDs with the matching tables in `aic79xx_osm_pci.c` and `aic79xx_pci.c` to see the distinction between Linux modalias matching and internal product-description matching.

## `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_proc.c`
- Purpose: `/proc`/`seq_file` support for inspecting controller state and optionally writing SEEPROM contents.
- Important symbols: `ahd_calc_syncsrate()` and `ahd_format_transinfo()` render negotiated transfer settings; `ahd_dump_target_state()` and `ahd_dump_device_state()` expose per-target/per-LUN queue state; `ahd_linux_show_info()` prints controller summary and EEPROM dump; `ahd_proc_write_seeprom()` validates checksum and writes a full `struct seeprom_config`.
- Dependencies: Linux `seq_file`, Linux SCSI target/device lookup, shared transfer-info structures, SEEPROM helpers (`ahd_acquire_seeprom`, `ahd_write_seeprom`, `ahd_read_seeprom`, `ahd_verify_cksum`).
- Integration role: diagnostic surface for administrators and developers; it reflects the runtime state maintained by the OSM and core negotiation logic.
- Risks: SEEPROM write path pauses the adapter and trusts the caller to provide exactly one valid `struct seeprom_config`; a bad but checksummed image can still reconfigure the board incorrectly.
- Study notes: useful for understanding how the driver interprets `ahd_transinfo` and per-device queue counters without reading raw structs.

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx.h`
- Purpose: shared core header for the older AIC7xxx family, included here because the AIC79xx stack reuses the same architectural patterns: SCB layout, target negotiation structures, EEPROM config format, chip feature/bug flags, and common core APIs.
- Important symbols: SCB access macros (`SCB_GET_TARGET`, `SCB_GET_CHANNEL`, `SCB_GET_LUN`), queue limits (`AHC_MAX_QUEUE`, `AHC_SCB_MAX_ALLOC`), `struct hardware_scb`, `struct scb`, `struct scb_data`, `struct seeprom_config`, `struct ahc_transinfo`, `struct ahc_initiator_tinfo`, `struct ahc_tmode_tstate`, and `struct ahc_softc`.
- Configuration content: rich enums for chip features, silicon bugs, runtime flags, negotiation modes, and queueing algorithms; these define most of the driver’s internal state machine vocabulary.
- Dependencies: pulls register definitions from `aic7xxx_reg.h` and declares many core interfaces for PCI setup, SCB management, reset/recovery, negotiation, and debug.
- Integration role: this is the conceptual template for the AIC79xx core. Even though names differ (`ahc_*` here vs `ahd_*` in the visible AIC79xx files), the same abstractions appear: hardware SCBs, DMA SG lists, EEPROM config, negotiation state, and queue control.
- Risks: the header is dense and mixes ABI-relevant hardware layout with policy/state flags; any layout change in `struct hardware_scb` or SG descriptors would affect DMA protocol with the sequencer.
- Study notes: start with `struct hardware_scb`, `struct scb`, `struct seeprom_config`, and `struct ahc_softc`; those explain most later driver code patterns.

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_93cx6.c`
- Purpose: bit-banged serial EEPROM read/write/checksum support for 93C46/56/66-class chips used to store board configuration.
- Important symbols: `struct seeprom_cmd`; opcode tables `seeprom_ewen`, `seeprom_ewds`, long variants, `seeprom_write`, `seeprom_read`; helper routines `send_seeprom_cmd()` and `reset_seeprom()`; public APIs `ahc_read_seeprom()`, `ahc_write_seeprom()`, and `ahc_verify_cksum()`.
- Dependencies: hardware access is abstracted through macros from `aic7xxx_93cx6.h`, which call `ahc_inb/outb` and device-write flushes; checksum verification depends on the layout of `struct seeprom_config`.
- Integration role: low-level persistence layer used by board attach and procfs write code to import/export controller NVRAM settings.
- Risks: entirely timing/order sensitive; `CLOCK_PULSE` busy-waits on ready bits; write support assumes only C46 or C56_66 address widths; checksum validation only checks additive checksum, not semantic correctness.
- Study notes: read this after `aic7xxx_93cx6.h`; the code is straightforward bit-serial protocol logic and is a good anchor for understanding how board config enters the driver.

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_93cx6.h`
- Purpose: interface contract for the 93Cx6 serial EEPROM helper, defining chip variants, descriptor wiring, register-access macros, and exported APIs.
- Important symbols: `seeprom_chip_t` (`C46`, `C56_66`); `struct seeprom_descriptor` with offsets and signal bitmasks (`sd_MS`, `sd_RDY`, `sd_CS`, `sd_CK`, `sd_DO`, `sd_DI`); macros `SEEPROM_INB`, `SEEPROM_OUTB`, `SEEPROM_STATUS_INB`, `SEEPROM_DATA_INB`.
- Dependencies: expects a valid `struct ahc_softc` and working `ahc_inb/ahc_outb/ahc_flush_device_writes`; `ahc_verify_cksum()` depends on `struct seeprom_config`.
- Integration role: decouples the serial EEPROM protocol engine from any specific register layout by packaging pin locations and offsets into `seeprom_descriptor`.
- Risks: the macros directly perform device I/O and flushes, so incorrect descriptor wiring will silently clock the wrong pins; no locking is built into this layer.
- Study notes: the descriptor fields are the key: once those are understood, the `.c` implementation reads like a pure software SPI/shift-register driver.
