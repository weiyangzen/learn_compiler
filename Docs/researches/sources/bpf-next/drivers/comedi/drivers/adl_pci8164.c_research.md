# Research: sources/bpf-next/drivers/comedi/drivers/adl_pci8164.c

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/drivers/adl_pci8164.c`
- Purpose: very thin register-window driver for the ADLink PCI-8164 motion-control card, exposing four “process” subdevices mirroring per-axis register pairs.
- Key symbols: axis/register macros `PCI8164_AXIS()`, `PCI8164_*_REG`, generic `adl_pci8164_insn_read()/write()`, `adl_pci8164_auto_attach()`.
- Dependencies: COMEDI PCI only; no IRQ, DMA, or helper subsystems.
- Integration role: creates 4 `COMEDI_SUBD_PROC` subdevices, each with 4 channels corresponding to axes, and maps reads/writes directly to per-axis command/status or buffer registers.
- Risks: essentially no policy or validation beyond width/range; this is a raw access wrapper, so semantics depend heavily on userspace knowing the board register model.
