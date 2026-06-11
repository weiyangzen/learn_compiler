# Research: sources/bpf-next/include/sound/gus.h

Source group: `group-003850-cca495d3c5ef`
Grouped report: `Docs/researches/groups/group-003850-cca495d3c5ef_research.md`

## `sources/bpf-next/include/sound/gus.h`
- Purpose: major hardware/driver header for Gravis UltraSound GF1/InterWave-family devices, covering registers, DMA, memory allocation, voices, timers, MIDI UART, PCM, and sequencer integration.
- Important symbols/configuration: GUS/GF1 port macros; global and per-voice GF1 registers; memory owner/block flags; interrupt-handler masks; core structs `snd_gf1_mem_block`, `snd_gf1_dma_block`, `snd_gus_voice`, `snd_gf1`, and `snd_gus_card`; inline I/O helpers such as `snd_gf1_select_voice()` and UART accessors; broad exported API for memory, DMA, reset, mixer, PCM, creation, IRQs, UART, DRAM access, and timers.
- Dependencies: ALSA PCM/rawmidi/timer/sequencer/device APIs and Linux I/O primitives.
- Integration role: equivalent to `emu10k1.h` for the GUS family: it is the internal ABI and hardware description used across the whole driver.
- Risks: direct port I/O, multiple DMA paths, onboard DRAM management, many spinlocks/mutexes, and shared voice state make this concurrency-heavy. The memory allocator includes ownership/share metadata, so bugs can corrupt synth samples rather than just stream buffers.
- Study notes: begin with `struct snd_gus_card` and nested `snd_gf1`, then the port/register layout, then memory allocation and voice lifecycle. The inline helpers show expected access patterns.
