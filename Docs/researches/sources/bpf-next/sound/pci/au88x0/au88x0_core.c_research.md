# Research: sources/bpf-next/sound/pci/au88x0/au88x0_core.c

Source group: `group-004238-9c5d04f4cbe7`
Grouped report: `Docs/researches/groups/group-004238-9c5d04f4cbe7_research.md`

## `sources/bpf-next/sound/pci/au88x0/au88x0_core.c`
Purpose: Main AU88x0 hardware core: mixer, SRC, FIFO, DMA, routing, resource management, IRQ handling, codec/SPDIF init, and top-level engine bring-up/shutdown.

Important symbols/configuration: `vortex_mixer_*`, `vortex_src_*`, `vortex_fifo_*`, `vortex_adbdma_*`, `vortex_wtdma_*`, `vortex_route*`, `vortex_adb_allocroute()`, `vortex_adb_setsrc()`, `vortex_interrupt()`, `vortex_core_init/shutdown()`. Resource classes are keyed by `VORTEX_RESOURCE_*`; routing chains are stored in ADB RAM.

Dependencies: central dependency hub for `au88x0.h` register macros, A3D/EQ/WT helpers, ALSA PCM/AC97/MIDI APIs, and low-level MMIO helpers.

Integration role: all higher-level PCM, mixer, A3D, EQ, WT, SPDIF, and codec paths eventually converge here. It allocates hardware resources, wires the dataflow graph, starts DMA, and services interrupts.

Risks: much code is reverse-engineered and comment-marked uncertain. Resource and route management depend on small linked-list-like hardware tables with “lifeboat” overflow guards; any corruption can wedge audio paths. Several paths are chip-conditional and incomplete (`WT` noted broken, AU8810 routes disabled for A3D). Some functions preserve historical oddities rather than clean abstractions. `vortex_core_init()` enables many blocks before default connections are made elsewhere.

Study notes: `vortex_adb_allocroute()` is the best entry point for understanding playback/capture topology. Playback types differ materially: ADB uses SRC+mixer, A3D uses SRC+A3D+XTALK, SPDIF bypasses mixer ownership. IRQ servicing mainly advances DMA page tables and calls `snd_pcm_period_elapsed()`.
