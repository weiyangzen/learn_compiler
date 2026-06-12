# Chunk Research: chunk_2d46cca31d4e_0002

Source: `sources/linux/drivers/scsi/advansys.c`
Line range: 8607-11554

## Scope

This chunk covers the tail of narrow-board device-variable initialization, narrow EEPROM read/write and configuration application, wide-board EEPROM defaults/read/write/application for PCI boards, the common `scsi_host_template`, board bring-up and release, VLB/EISA/PCI probe/remove paths, and module registration.

## APIs and Entry Points

- `AscInitAscDvcVar()` tail, lines 8607-8663: finishes initializing `ASC_DVC_VAR` defaults for narrow boards, including queue counters, tagged-queue flags, default SCSI ID, DMA count, transfer-period table, Ultra PCI detection, and per-target queue/tag defaults.
- Narrow EEPROM helpers, lines 8665-8926:
  - `AscWriteEEPCmdReg()` retries writes to the EEPROM command register and verifies the readback.
  - `AscWaitEEPRead()` and `AscWaitEEPWrite()` provide fixed `mdelay()` waits.
  - `AscReadEEPWord()` disables EEPROM writes, sends a read command, and returns `IOP_EEP_DATA`.
  - `AscGetEEPConfig()` reads `ASCEEP_CONFIG` words, handles VL versus non-VL address ranges, byte-unswaps char fields with `le16_to_cpu()`, and returns the checksum sum.
  - `AscTestExternalLram()` probes queue-address LRAM for external memory by writing `0x55AA` at queue 241 and restoring on success.
  - `AscWriteEEPDataReg()`, `AscWriteEEPWord()`, `AscSetEEPConfigOnce()`, and `AscSetEEPConfig()` write and verify EEPROM contents, with checksum regeneration and retry loops.
- Narrow configuration entry points, lines 8928-9230:
  - `AscInitFromEEP()` stops/resets the chip if needed, reads EEPROM, recovers selected auto-config fields, handles checksum failure and EEPROM-less Ultra 3050 defaults, maps EEPROM values into `ASC_DVC_VAR`/`ASC_DVC_CFG`, clamps queue depths, sets target transfer defaults, and may rewrite EEPROM.
  - `AscInitGetConfig()` verifies the signature, calls `AscInitAscDvcVar()` and `AscInitFromEEP()`, caps reset wait, and logs warnings/errors.
  - `AscInitSetConfig()` verifies the signature again, repairs config MSW bits, resolves command-queuing/disconnect conflicts, applies PCI bug-fix flags for older narrow PCI devices, and sets the chip SCSI ID for non-PCI paths.
- Wide EEPROM static data and helpers under `CONFIG_PCI`, lines 9248-10604:
  - `Default_3550_EEPROM_Config`, `Default_38C0800_EEPROM_Config`, and `Default_38C1600_EEPROM_Config` provide fallback EEPROM layouts.
  - `ADVEEP_*_Config_Field_IsChar` tables mark which 16-bit EEPROM words hold byte fields needing endian correction.
  - `AdvWaitEEPCmd()` waits for `ASC_EEP_CMD_DONE` and calls `BUG()` if the command does not complete.
  - `AdvReadEEPWord()` reads one wide EEPROM word.
  - `AdvSet3550EEPConfig()`, `AdvSet38C0800EEPConfig()`, and `AdvSet38C1600EEPConfig()` write config words, checksum word, and OEM/control words, using field tables for byte swapping.
  - `AdvGet3550EEPConfig()`, `AdvGet38C0800EEPConfig()`, and `AdvGet38C1600EEPConfig()` read EEPROMs, return the checksum sum over config words, and endian-correct char fields.
  - `AdvInitFrom3550EEP()`, `AdvInitFrom38C0800EEP()`, and `AdvInitFrom38C1600EEP()` validate EEPROM checksums, restore defaults and serial numbers on failure, rewrite EEPROM, map EEPROM settings into `ADV_DVC_VAR`/`ADV_DVC_CFG`, clamp queue depths, derive SDTR masks for 38C0800/38C1600, and map termination policy.
  - `AdvInitGetConfig()` prepares wide PCI configuration, records PCI parity handling, validates chip type/signature, resets the chip, dispatches to the chip-specific EEPROM initializer, and logs warnings/errors.
- Common SCSI template and board lifecycle, lines 10606-11182:
  - `advansys_template` wires the driver into the SCSI midlayer with info, queuecommand, reset, BIOS param, device configure, optional proc show, and per-command private storage.
  - `advansys_wide_init_chip()` allocates coherent carrier/request memory and an SG DMA pool, then calls the chip-specific wide microcode initializer.
  - `advansys_wide_free_mem()` releases wide-board DMA resources.
  - `advansys_board_found()` is the central bring-up routine for narrow and wide boards. It initializes board-private state, reads board config, saves EEPROM snapshots for proc output, configures `Scsi_Host` limits, reads BIOS metadata, requests IRQs, initializes chip firmware, registers the host, and scans.
  - `advansys_release()` removes the SCSI host, frees IRQs and board resources, and drops the host reference.
- Bus front ends and module registration, lines 11184-11554:
  - VLB: `_asc_def_iop_base`, `advansys_vlb_irq_no()`, `advansys_vlb_probe()`, `advansys_vlb_remove()`, and `advansys_vlb_driver`.
  - EISA: `advansys_eisa_table`, `struct eisa_scsi_data`, `advansys_eisa_irq_no()`, `advansys_eisa_probe()`, `advansys_eisa_remove()`, and `advansys_eisa_driver`.
  - PCI: `advansys_pci_tbl`, `advansys_set_latency()`, `advansys_pci_probe()`, `advansys_pci_remove()`, and `advansys_pci_driver`.
  - Module entry/exit: `advansys_init()` registers VLB, EISA, then PCI drivers with rollback; `advansys_exit()` unregisters in reverse order. Firmware declarations name narrow and wide microcode blobs.

## Control Flow

- Narrow probe path:
  1. Bus probe allocates a `Scsi_Host` and calls `advansys_board_found()` with `ASC_IS_VL`, `ASC_IS_EISA`, or `ASC_IS_PCI`.
  2. `advansys_board_found()` initializes `ASC_DVC_VAR`, chooses IRQ sharing policy, and calls `AscInitGetConfig()`.
  3. `AscInitGetConfig()` calls `AscInitAscDvcVar()` and `AscInitFromEEP()`.
  4. `AscInitFromEEP()` stops/resets hardware, reads EEPROM, normalizes config, sets queue/SDTR/tag/scsi-id state, and optionally rewrites a bad EEPROM.
  5. `advansys_board_found()` snapshots EEPROM-derived state, calls `AscInitSetConfig()`, configures `Scsi_Host`, requests IRQ, allocates `overrun_buf`, calls `AscInitAsc1000Driver()`, adds the host, and scans.
- Wide PCI probe path:
  1. `advansys_pci_probe()` enables the PCI device, requests regions, sets bus mastering/latency, allocates `Scsi_Host`, marks wide devices via `ASC_IS_WIDE_BOARD`, and calls `advansys_board_found()`.
  2. `advansys_board_found()` maps PCI BAR 1 with `pci_ioremap_bar()`, sets `ADV_DVC_VAR` pointers/chip type, and calls `AdvInitGetConfig()`.
  3. `AdvInitGetConfig()` validates signature/chip type, resets the chip, and dispatches to `AdvInitFrom3550EEP()`, `AdvInitFrom38C0800EEP()`, or `AdvInitFrom38C1600EEP()`.
  4. The selected `AdvInitFrom*EEP()` reads EEPROM, repairs default config on checksum failure, maps settings into runtime state, and returns warning bits.
  5. `advansys_board_found()` snapshots wide EEPROM-derived state, configures `Scsi_Host`, reads BIOS LRAM metadata, requests IRQ, calls `advansys_wide_init_chip()`, adds the host, and scans.
- Error paths in `advansys_board_found()` unwind in stages: wide `iounmap()` on config failure, IRQ free after `request_irq()`, narrow overrun or wide DMA memory cleanup after chip-init failure, then host/region cleanup in the bus-specific probe caller.

## State and Data Mutations

- Narrow runtime state:
  - `ASC_DVC_VAR` receives bus type, driver pointer, config pointer, I/O base, queue counters, chip version, SDTR table/indexes, max DMA count, SCSI ID, queue limits, EEPROM flags, `init_state`, `err_code`, and per-target queue/tag/period state.
  - `ASC_DVC_CFG` receives SDTR/disconnect/tag settings, chip SCSI ID, adapter info, max tag queue per target, and later proc snapshot data through `boardp->eep_config.asc_eep`.
  - `asc_dvc->bus_type` may be rewritten from `ASC_IS_PCI` to `ASC_IS_PCI_ULTRA`; later code explicitly warns to use bitwise tests only.
- Wide runtime state:
  - `ADV_DVC_VAR` receives driver/config pointers, chip type, memory-mapped I/O base, parity-control flag, chip version, EEPROM capability masks (`wdtr_able`, `sdtr_able`, `ppr_able`, `tagqng_able`, `ultra_able`), queue limits, host SCSI ID, start-motor mask, BIOS controls, termination, and DMA carrier state.
  - `ADV_DVC_CFG` receives disconnect enable, serial words, termination, and control flags.
  - `boardp` stores wide BAR mapping, legacy I/O port, request-pool pointers, SG pool, BIOS LRAM fields, EEPROM snapshots, IRQ, device pointer, and `init_tidmask`.
- `Scsi_Host` state:
  - The common path sets channel, target/LUN/CDB limits, `io_port`, `this_id`, `can_queue`, `sg_tablesize`, BIOS base, `dma_channel`, and eventually registers/scans with the SCSI core.
- Hardware state:
  - EEPROM command/data registers, config MSW/LSW, chip reset/control registers, GPIO for 38C1600 function 1, LRAM BIOS fields, PCI command/latency registers, interrupt registration, and chip microcode initialization are all touched.

## Dependencies

- Earlier in the file:
  - Structs and constants: `ASC_DVC_VAR`, `ADV_DVC_VAR`, `ASC_DVC_CFG`, `ADV_DVC_CFG`, `ASCEEP_CONFIG`, `ADVEEP_*_CONFIG`, `struct asc_board`, `ASC_NARROW_BOARD`, board flags, chip IDs, EEPROM address ranges, queue limits, transfer constants, termination masks, and warning/error codes.
  - Register helpers/macros: `AscGetChip*`, `AscSetChip*`, `AdvRead*Register`, `AdvWrite*Register`, `AdvReadWordLram`, `inp/inpw/outp/outpw`, `AscFindSignature()`, `AdvFindSignature()`, `AscGetChipBiosAddress()`, and LRAM/queue address helpers.
  - Firmware/microcode initializers and ISR paths: `AscInitAsc1000Driver()`, `AdvInitAsc3550Driver()`, `AdvInitAsc38C0800Driver()`, `AdvInitAsc38C1600Driver()`, `advansys_interrupt()`, `advansys_queuecommand()`, `advansys_reset()`, `advansys_biosparam()`, `advansys_sdev_configure()`, and optional proc/debug functions.
- Kernel APIs:
  - SCSI: `scsi_host_alloc()`, `shost_priv()`, `scsi_add_host()`, `scsi_scan_host()`, `scsi_remove_host()`, `scsi_host_put()`, `struct scsi_host_template`.
  - PCI/EISA/ISA driver cores: `pci_enable_device()`, `pci_request_regions()`, `pci_ioremap_bar()`, `pci_set_master()`, `pci_{read,write}_config_*()`, `pci_register_driver()`, `eisa_driver_register()`, `isa_register_driver()`, and related remove/unregister helpers.
  - DMA/IRQ/resource management: `dma_alloc_coherent()`, `dma_free_coherent()`, `dma_pool_create()`, `dma_pool_destroy()`, `dma_unmap_single()`, `request_irq()`, `free_irq()`, `request_region()`, `release_region()`, `iounmap()`, `kzalloc()`, `kfree()`.

## Risks and Edge Cases

- `AdvWaitEEPCmd()` calls `BUG()` if a wide EEPROM command never completes, which turns an EEPROM/hardware timeout into a fatal kernel failure rather than a recoverable probe error.
- Several EEPROM paths rewrite hardware EEPROM automatically after checksum failure. This repairs defaults but can permanently overwrite partially valid configuration, though serial words are preserved.
- Narrow `AscInitFromEEP()` treats checksum failure on `ASC_CHIP_VER_PCI_ULTRA_3050` as an EEPROM-less board and fills synthetic defaults, including adapter info marker `0xBB`.
- `AscTestExternalLram()` only restores the saved LRAM word if the test write reads back successfully. On a failed test, the attempted write may still have changed hardware state without restoration.
- `advansys_wide_init_chip()` allocates multiple DMA resources; on an allocation failure it returns `ADV_ERROR` without locally freeing already allocated resources. The caller's `err_free_mem` path handles this, so callers must preserve that unwind contract.
- `advansys_eisa_probe()` frees failed `data->host[]` entries with `kfree()` in `free_data`, but successful host allocations are normally owned/released via `advansys_release()` and `scsi_host_put()`. Cross-check with current kernel ownership expectations is needed outside this chunk.
- `advansys_vlb_probe()` sets `board->irq` from `advansys_vlb_irq_no()` but does not reject zero locally; `request_irq()` later reports invalid IRQ. This is functional but makes the failure later and less specific.
- `advansys_board_found()` passes `pdev` into `AscInitSetConfig()` for narrow non-PCI boards as `NULL`; this is safe only because the `pdev->device` access is guarded by `asc_dvc->bus_type & ASC_IS_PCI`.
- `asc_dvc->bus_type` mutation to `ASC_IS_PCI_ULTRA` means exact equality checks against `ASC_IS_PCI` after `AscInitGetConfig()` can be wrong. The chunk includes one comment warning about this dependency.
- Endian handling depends on the `*_Field_IsChar` tables matching the packed EEPROM struct layouts exactly. Any struct layout change must update the corresponding table.

## Unresolved Cross-Chunk References

- The beginning of `AscInitAscDvcVar()` is before this chunk; earlier default initialization may affect fields not visible here.
- Definitions of EEPROM structs and field ordering are before this chunk; correctness of checksum loops and char-field tables depends on those definitions.
- `AscInitAsc1000Driver()` and the wide `AdvInitAsc*Driver()` implementations are earlier; this chunk allocates resources and invokes them but does not show how microcode consumes `carrier`, `adv_reqp`, queue limits, or termination state.
- ISR, queuecommand, reset, BIOS parameter, and per-device configuration callbacks are outside this chunk but are referenced by `advansys_template` and by requested IRQs.
- Proc/debug reporting functions earlier in the file consume the EEPROM snapshots populated by `advansys_board_found()`.
- The top-level build configuration (`CONFIG_PCI`, `CONFIG_ISA`, `CONFIG_PROC_FS`) determines which pieces compile and which bus paths are reachable.
