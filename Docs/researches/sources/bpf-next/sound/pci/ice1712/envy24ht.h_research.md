# Research: sources/bpf-next/sound/pci/ice1712/envy24ht.h

Source group: `group-004248-143090f56261`
Grouped report: `Docs/researches/groups/group-004248-143090f56261_research.md`

## `sources/bpf-next/sound/pci/ice1712/envy24ht.h`
Purpose: register map and EEPROM layout definitions for the related VT1724/Envy24HT family, not the original ICE1712 path implemented in `ice1712.c`.

Important symbols/configuration:
- `ICE_EEP2_*`: EEPROM field indices for version-2 layout.
- `VT1724_REG_*`, `VT1724_MT_*`: direct and multitrack register offsets and bitfields for reset, IRQs, AC97, I2C, GPIO, DMA, I2S, S/PDIF, and routing.
- `ICEREG1724` and `ICEMT1724` compute MMIO/PIO offsets from `struct snd_ice1712`.
- Declares `snd_vt1724_read_i2c` / `snd_vt1724_write_i2c`.

Dependencies:
- Includes ALSA control/AC97/rawmidi/I2C/PCM headers and `ice1712.h`, implying shared struct usage with separate VT1724 implementation files.

Integration role:
- Provides the hardware ABI for VT1724-specific driver code elsewhere.
- Shares the `snd_ice1712` struct, allowing one broader driver family to host both ICE1712 and VT1724 devices.

Risks:
- This header is easy to confuse with `ice1712.h`; register names overlap conceptually but not numerically.
- Comments note unsupported or odd areas, e.g. no consumer AC97, GPIO direction quirks on reset/TESTEN.

Study notes:
- For this work item it is supporting context only; no visible caller in the provided ICE1712 subset uses these macros directly.
- The presence of VT1724 fields inside `struct snd_ice1712` explains some seemingly extra members in `ice1712.h`.
