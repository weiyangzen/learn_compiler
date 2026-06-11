# Research: sources/bpf-next/sound/pci/cs46xx/cs46xx.h

Source group: `group-004240-1b2408f0512c`
Grouped report: `Docs/researches/groups/group-004240-1b2408f0512c_research.md`

## `sources/bpf-next/sound/pci/cs46xx/cs46xx.h`
- Purpose: shared hardware definition and interface header for the CS46xx driver family. It contains the MMIO register map, bitfields, DMA/SP memory layout, driver state structs, and exported helper prototypes.
- Important symbols/configuration: `BA0_*` and `BA1_*` define direct register and DSP memory offsets; `HISR_*`, `MIDCR_*`, `ACCTL_*`, and many other masks describe hardware ABI precisely. `struct snd_cs46xx` is the core device state, including mapped regions, AC97s, PCM/MIDI/gameport state, amplifier hooks, and optional new-DSP members. `struct snd_cs46xx_pcm` and `struct snd_cs46xx_region` describe PCM channel state and BAR subregions.
- Dependencies: ALSA PCM/rawmidi/ac97 APIs, `pcm-indirect`, and `cs46xx_dsp_spos.h`. The header exposes both old and new DSP integration points through `#ifdef CONFIG_SND_CS46XX_NEW_DSP`.
- Integration role: this is the contract between `cs46xx.c` and the hidden implementation objects from the Makefile. It also serves as the chip ABI reference for low-level register programming and suspend/resume state handling.
- Risks: the macro surface is very large and conditioned by `NO_CS4610`/`NO_CS4612`/`NO_CS4615`, so compile-time configuration changes the valid register universe. The header duplicates `CS46XX_DSP_CAPTURE_CHANNEL` twice. Many fields are raw integers or function pointers, which keeps the driver flexible but weakens type safety around hardware state transitions.
- Study notes: if following cs46xx behavior without the hidden `.c` files, this header is the main source of truth for hardware concepts: host/DSP DMA, AC97 link control, MIDI UART, joystick, and DSP-side memory layout.
