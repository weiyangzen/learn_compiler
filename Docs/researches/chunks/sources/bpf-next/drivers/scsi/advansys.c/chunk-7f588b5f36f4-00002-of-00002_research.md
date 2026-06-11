## `sources/bpf-next/drivers/scsi/advansys.c`

This chunk covers AdvanSys SCSI adapter initialization, EEPROM handling, board discovery, resource setup/teardown, and module registration for narrow and wide boards across VLB, EISA, and PCI buses.

Important symbols and flow:
- Narrow-board EEPROM/config path: `AscReadEEPWord()`, `AscGetEEPConfig()`, `AscSetEEPConfig()`, `AscInitFromEEP()`, `AscInitGetConfig()`, `AscInitSetConfig()`.
- Wide-board EEPROM/config path under `CONFIG_PCI`: default EEPROM structs for `3550`, `38C0800`, `38C1600`; field-endianness masks like `ADVEEP_38C1600_Config_Field_IsChar`; read/write helpers `AdvReadEEPWord()`, `AdvSet*EEPConfig()`, `AdvGet*EEPConfig()`, and init mappers `AdvInitFrom*EEP()`.
- SCSI integration: `advansys_template` wires the driver into the SCSI mid-layer with `queuecommand`, reset, BIOS geometry, device configuration, and private command size.
- Board setup: `advansys_board_found()` configures device-private state, reads EEPROM-derived queue/termination/ID data, sets `Scsi_Host` limits, requests IRQs, initializes chip firmware/microcode paths, adds the host, and starts scanning.
- Resource lifecycle: `advansys_wide_init_chip()`, `advansys_wide_free_mem()`, `advansys_release()`, bus-specific probe/remove functions.
- Bus registration: VLB via `isa_driver`, EISA via `eisa_driver`, PCI via `pci_driver`; module init/exit registers/unregisters them in order.
- Firmware ABI declarations: `MODULE_FIRMWARE()` names `advansys/mcode.bin`, `3550.bin`, `38C0800.bin`, and `38C1600.bin`.

Dependencies and integration role:
- Heavily tied to Linux kernel SCSI, PCI, EISA, ISA, DMA, I/O-port, MMIO, IRQ, and firmware infrastructure.
- Uses many hardware helper routines/macros defined outside this chunk, including register accessors, LRAM accessors, chip reset/init routines, EEPROM constants, queue limits, and board type predicates.
- `CONFIG_PCI`, `CONFIG_ISA`, and `CONFIG_PROC_FS` gate major feature paths.
- EEPROM contents directly configure SCSI ID, queue depth, disconnect/tagging, synchronous/wide transfer capabilities, termination, BIOS control, reset wait, and serial data.

Risks and sharp edges:
- EEPROM checksum failure can trigger automatic EEPROM rewrite, so init has persistent hardware side effects.
- Endianness handling depends on parallel “field is char” structs staying exactly layout-compatible with EEPROM config structs.
- `AdvWaitEEPCmd()` calls `BUG()` if EEPROM command completion times out, making a hardware fault fatal.
- Probe cleanup is complex across partially initialized resources; the EISA failure path visibly uses `kfree()` on `Scsi_Host *` entries rather than the normal release path.
- Several delays use `mdelay()`, including long reset/EEPROM waits, so probe/init can busy-wait.
- Queue and scatter-gather limits are derived from EEPROM but clamped; bad EEPROM values may still affect host behavior before/around correction.

Study notes:
- Read this chunk as the bridge between low-level adapter EEPROM/register state and Linux `Scsi_Host` registration.
- Narrow boards use I/O ports; wide PCI boards use MMIO via `pci_ioremap_bar()` plus DMA-coherent carrier/request memory.
- The three wide EEPROM formats are similar but differ in SDTR speed encoding, termination fields, and PCI subsystem/default handling.
- `advansys_board_found()` is the central integration point: most bus-specific probes only allocate a host, set basic board fields, then delegate to it.
