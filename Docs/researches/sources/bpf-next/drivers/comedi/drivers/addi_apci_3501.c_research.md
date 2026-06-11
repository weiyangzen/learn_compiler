# Research: sources/bpf-next/drivers/comedi/drivers/addi_apci_3501.c

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_3501.c`
- Purpose: APCI-3501 analog output driver with EEPROM-backed channel-count discovery, 2 DI, 2 DO, and a readable internal EEPROM subdevice.
- Key symbols: AO register macros, EEPROM access helpers `apci3501_eeprom_wait()`, `apci3501_eeprom_readw()`, `apci3501_eeprom_get_ao_n_chan()`, AO write path `apci3501_ao_insn_write()`, EEPROM subdevice read `apci3501_eeprom_insn_read()`.
- Dependencies: COMEDI PCI, AMCC S5933 NVRAM register layout, readback support for AO.
- Integration role: `auto_attach` probes BAR0/1, infers whether the board has 4 or 8 AO channels from EEPROM contents, and creates AO, DI, DO, placeholder timer/watchdog, and EEPROM memory subdevices.
- Risks:
  - Comments and control bits around bipolar/unipolar wording are internally inconsistent; code clearly toggles one global range mode for all AO channels.
  - EEPROM parsing is schema-like but lightly validated; if EEPROM contents are unexpected, AO channel count can become 0 and disable the AO subdevice.
