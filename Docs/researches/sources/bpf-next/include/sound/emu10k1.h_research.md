# Research: sources/bpf-next/include/sound/emu10k1.h

Source group: `group-003850-cca495d3c5ef`
Grouped report: `Docs/researches/groups/group-003850-cca495d3c5ef_research.md`

## `sources/bpf-next/include/sound/emu10k1.h`
- Purpose: the central hardware/driver header for Creative EMU10K1/Audigy-family devices, covering PCI registers, indexed voice registers, DSP/FX, MIDI, PCM, memory management, FPGA routing for E-MU cards, and the core driver state.
- Important symbols/configuration: `SUB_REG`/`SUB_REG_NC` macros that encode sub-register metadata into a combined register constant; large PCI register set (`PTR`, `DATA`, `IPR`, `HCFG`, etc.); per-voice register map (`CPF`, `PTRX`, `CVCF`, `CCCA`, `CCR`, etc.); EMU1010/Hana FPGA registers and routing source/destination IDs; major structs `snd_emu10k1`, `snd_emu10k1_pcm`, `snd_emu10k1_voice`, `snd_emu10k1_fx8010`, `snd_emu10k1_midi`, `snd_emu_chip_details`; many exported routines for creation, PCM, mixer, interrupts, register I/O, firmware, power management, memory allocation, and voice allocation.
- Dependencies: extensive ALSA core, rawmidi, hwdep, AC97, util_mem, timer, firmware, Linux locking/IO headers, plus UAPI `sound/emu10k1.h`.
- Integration role: this is effectively both datasheet summary and driver-internal ABI for the whole EMU10K1/Audigy stack, including SB Live, Audigy, E-MU 1010, and related hardware variants.
- Risks: high hardware complexity and lots of side effects. The comments explicitly mark some registers/functions as dangerous or meaningless on certain chips/voice modes. DMA mask differences, cache behavior, stereo-pair semantics, many spinlocks, and config-specific suspend state make this area error-prone.
- Study notes: start from `struct snd_emu10k1`, then learn the indexed register model (`PTR`/`DATA`), then the voice playback pipeline comments, then the FPGA routing tables for E-MU boards. The narrative comments are unusually valuable here.
