# Research: sources/bpf-next/sound/pcmcia/pdaudiocf/pdaudiocf.h

Source group: `group-004260-49cb49706735`
Grouped report: `Docs/researches/groups/group-004260-49cb49706735_research.md`

## `sources/bpf-next/sound/pcmcia/pdaudiocf/pdaudiocf.h`
- Purpose: PDAudioCF register map, device state structure, inline register accessors, and cross-file function declarations.
- Important symbols/configuration: register definitions `PDAUDIOCF_REG_*`; SCR/ISR/IER bitfields for reset, power, format, LEDs, recording, and IRQ causes; chip-state flags `PDAUDIOCF_STAT_*`; main `struct snd_pdacf`; inline helpers `pdacf_reg_write()` and `pdacf_reg_read()`.
- Dependencies: ALSA PCM and AK4117, Linux I/O/IRQ, PCMCIA headers.
- Integration role: provides the shared hardware contract for the front-end, PCM, IRQ, and core implementation files listed in the Makefile.
- Risks: `regmap[8]` is only a shadow for writes and does not guarantee hardware state; many runtime fields in `struct snd_pdacf` are PCM-position and format caches that likely interact with interrupt code not shown here.
- Study notes: the key fields to track when reading the rest of the driver are `chip_status`, `pcm_*` ring/format members, the AK4117 lock/state, and the PCMCIA `p_dev` handle.
