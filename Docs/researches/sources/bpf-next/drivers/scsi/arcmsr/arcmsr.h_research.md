# Research: sources/bpf-next/drivers/scsi/arcmsr/arcmsr.h

Source group: `group-003177-cf7d963c06e8`
Grouped report: `Docs/researches/groups/group-003177-cf7d963c06e8_research.md`

## `sources/bpf-next/drivers/scsi/arcmsr/arcmsr.h`
- Purpose: primary hardware/protocol header for the Areca RAID driver, defining command formats, message/control codes, adapter variants, MMIO register blocks, DMA SG formats, and the core adapter/CCB structures.
- Important symbols: driver limits/version constants, firmware messaging structs (`CMD_MESSAGE`, `QBUFFER`, `FIRMWARE_INFO`), SG entry layouts (`SG32ENTRY`, `SG64ENTRY`), adapter-type-specific message unit structs (`MessageUnit_A`..`F`), `AdapterControlBlock`, `CommandControlBlock`, and many doorbell/interrupt/register macros per hardware generation.
- Dependencies: Linux PCI/SCSI/interrupt types, DMA address model, and the rest of the arcmsr implementation. Externs tie this header to sysfs and IOP message-buffer helpers.
- Integration role: de facto ABI surface between host driver, firmware, and MMIO hardware. `AdapterControlBlock` centralizes runtime state: queue indices, locks, firmware properties, coherent-memory pointers, message buffers, timers, and per-adapter register mappings.
- Risks: very large mixed-purpose header with legacy style, many packed/wire structs and chip-generation-specific constants; comments indicate multiple incompatible hardware families sharing one codebase, raising maintenance cost and misprogramming risk.
- Study notes: read `AdapterControlBlock` first, then map relevant message-unit struct for each adapter type. The command path revolves around `CommandControlBlock` embedding `ARCMSR_CDB`.
