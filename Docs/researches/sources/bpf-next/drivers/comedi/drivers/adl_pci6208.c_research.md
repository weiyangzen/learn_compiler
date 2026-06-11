# Research: sources/bpf-next/drivers/comedi/drivers/adl_pci6208.c

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/drivers/adl_pci6208.c`
- Purpose: PCI driver for ADLink PCI-6208/6216 analog-output boards, plus 4 DI and 4 DO.
- Key symbols: AO status/control register macros, `pci6208_ao_eoc()`, `pci6208_ao_insn_write()`, DI/DO `insn_bits`, `pci6208_auto_attach()`.
- Dependencies: COMEDI PCI, `comedi_timeout()` for DAC-ready polling, `comedi_offset_munge()` because hardware expects two’s-complement AO values, readback helper for AO.
- Integration role: always exposes 16 AO channels even though comments note upper 8 are not physically usable on PCI-6208; also exposes small digital I/O subdevices.
- Risks: userspace can address nominal channels that may not exist electrically on PCI-6208 hardware; driver intentionally does not distinguish 6208 vs 6216 at runtime.
