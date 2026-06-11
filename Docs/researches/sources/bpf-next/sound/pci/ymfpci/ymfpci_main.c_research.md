# Research: sources/bpf-next/sound/pci/ymfpci/ymfpci_main.c

Source group: `group-004260-49cb49706735`
Grouped report: `Docs/researches/groups/group-004260-49cb49706735_research.md`

## `sources/bpf-next/sound/pci/ymfpci/ymfpci_main.c`
- Purpose: main Yamaha DS-XG implementation covering AC97 access, firmware loading, DSP memory layout, voice allocation, PCM playback/capture, SPDIF, mixer controls, timer support, proc diagnostics, and suspend/resume.
- Important symbols/configuration: rate/filter helpers `snd_ymfpci_calc_delta/lpfK/lpfQ`; hardware refcounting via `snd_ymfpci_hw_start()`/`snd_ymfpci_hw_stop()`; voice lifecycle `snd_ymfpci_voice_alloc/free()`; PCM callbacks and interrupt handlers; SPDIF controls `snd_ymfpci_spdif_*`; firmware names `yamaha/ds1_dsp.fw`, `yamaha/ds1_ctrl.fw`, `yamaha/ds1e_ctrl.fw`; memory allocator `snd_ymfpci_memalloc()`.
- Dependencies: Linux MMIO/IRQ/firmware/waitqueue APIs, ALSA AC97/PCM/control/timer/rawmidi, and the front-end in `ymfpci.c`.
- Integration role: this is the real engine behind the front-end: it downloads DSP/controller microcode, allocates control banks, exposes multiple PCM devices, services interrupts, and restores state across power transitions.
- Risks: many paths rely on bank-flip timing and cached positions updated from IRQ context; `snd_ymfpci_irq_wait()` is a sleep/poll workaround rather than a strict completion mechanism; only one special 44.1 kHz slot on YMF754 is tracked via `src441_used`; firmware size checks are exact and hard-fail initialization.
- Study notes: read in this order: create/reset/firmware path, `snd_ymfpci_memalloc()`, voice allocation, playback/capture prepare/trigger/pointer, then mixer/SPDIF controls; the driver is easier to understand if you treat it as a DSP-control-memory scheduler rather than a conventional ring-buffer DMA engine.
