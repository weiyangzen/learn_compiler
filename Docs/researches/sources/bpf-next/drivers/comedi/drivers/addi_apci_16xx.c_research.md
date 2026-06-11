# Research: sources/bpf-next/drivers/comedi/drivers/addi_apci_16xx.c

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_16xx.c`
- Purpose: TTL digital I/O driver for APCI-1648/APCI-1696, implemented as 32-channel COMEDI DIO subdevices.
- Key symbols: register macros `APCI16XX_IN/OUT/DIR_REG(x)`, `apci16xx_insn_config()`, `apci16xx_dio_insn_bits()`, `apci16xx_boardtypes[]`.
- Dependencies: COMEDI PCI core and generic DIO helpers (`comedi_dio_insn_config()`, `comedi_dio_update_state()`).
- Integration role: `auto_attach` derives number of 32-channel subdevices from board metadata and initializes per-subdevice direction registers to all-input.
- Risks: direction is configured in 8-bit port groups via masks selected from channel number; callers expecting single-bit direction changes will still reprogram an entire port.
