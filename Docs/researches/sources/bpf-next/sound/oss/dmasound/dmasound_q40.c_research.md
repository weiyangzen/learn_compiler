# Research: sources/bpf-next/sound/oss/dmasound/dmasound_q40.c

Source group: `group-004233-f42b23efe6fd`
Grouped report: `Docs/researches/groups/group-004233-f42b23efe6fd_research.md`

## `sources/bpf-next/sound/oss/dmasound/dmasound_q40.c`
Purpose: Q40/Q60 backend for the OSS DMA sound core. It supports simple 8-bit playback and software rate adaptation for hardware that only runs at 10 kHz or 20 kHz.

Important symbols/configuration: `machQ40`, defaults `def_hard`/`def_soft`, and three translator tables `transQ40Normal`, `transQ40Expanding`, `transQ40Compressing`. `Q40Init()` picks exact-rate, expansion, or compression mode based on `catchRadius` and requested speed. `expand_bal`/`expand_data` hold state across writes for sample-rate conversion. IRQ flow is split across `Q40StereoInterrupt()`, `Q40MonoInterrupt()`, and `Q40Interrupt()`.

Dependencies/integration: depends on Q40 register macros and interrupt APIs from `asm/q40ints.h` / `asm/q40_master.h`, plus the 8-bit law conversion tables exported by the core. It installs itself by setting `dmasound.mach = machQ40` when `MACH_IS_Q40` and then calling `dmasound_init()`.

Risks: only 8-bit formats are supported; 16-bit hooks are `NULL`. `Q40PlayNextFrame()` tears down and re-requests the sample IRQ on each frame depending on mono/stereo state, which is unusual and potentially fragile. `Q40SetVolume()` is stubbed and returns `0`, so mixer semantics are effectively absent. Like the core, this file visibly relies on a `catchRadius` symbol that is not declared in the visible subset.

Study notes: unlike Paula, the interesting part here is the software resampler. The `ctx` and `ctc` variants are not generic SRC; they are simple stateful duplicate/drop algorithms driven by `expand_bal`.
