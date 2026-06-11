# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_93cx6.h

Source group: `group-003173-402fd471a114`
Grouped report: `Docs/researches/groups/group-003173-402fd471a114_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_93cx6.h`
- Purpose: interface contract for the 93Cx6 serial EEPROM helper, defining chip variants, descriptor wiring, register-access macros, and exported APIs.
- Important symbols: `seeprom_chip_t` (`C46`, `C56_66`); `struct seeprom_descriptor` with offsets and signal bitmasks (`sd_MS`, `sd_RDY`, `sd_CS`, `sd_CK`, `sd_DO`, `sd_DI`); macros `SEEPROM_INB`, `SEEPROM_OUTB`, `SEEPROM_STATUS_INB`, `SEEPROM_DATA_INB`.
- Dependencies: expects a valid `struct ahc_softc` and working `ahc_inb/ahc_outb/ahc_flush_device_writes`; `ahc_verify_cksum()` depends on `struct seeprom_config`.
- Integration role: decouples the serial EEPROM protocol engine from any specific register layout by packaging pin locations and offsets into `seeprom_descriptor`.
- Risks: the macros directly perform device I/O and flushes, so incorrect descriptor wiring will silently clock the wrong pins; no locking is built into this layer.
- Study notes: the descriptor fields are the key: once those are understood, the `.c` implementation reads like a pure software SPI/shift-register driver.
