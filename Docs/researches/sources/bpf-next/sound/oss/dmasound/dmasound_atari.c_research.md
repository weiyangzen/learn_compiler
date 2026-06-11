# Research: sources/bpf-next/sound/oss/dmasound/dmasound_atari.c

Source group: `group-004232-b4b54cde4082`
Grouped report: `Docs/researches/groups/group-004232-b4b54cde4082_research.md`

## `sources/bpf-next/sound/oss/dmasound/dmasound_atari.c`
Purpose: legacy OSS DMA sound implementation for Atari TT and Falcon hardware, including format conversion, DMA queue feeding, IRQ handling, mixer/ioctl behavior, and platform-specific `MACHINE` definitions.

Important symbols/configuration: translation functions `ata_ct_*` and `ata_ctx_*` convert from user formats into hardware-ready frames, with “x” variants handling sample-rate expansion. `TTInit()`/`FalconInit()` choose nearest hardware rate, configure DMA mode, and select normal vs expanding translation tables. `AtaPlay()`, `AtaPlayNextFrame()`, and `AtaInterrupt()` implement the queue/DMA scheduler around `write_sq`. Mixer support is split across `AtaMixerIoctl()`, `TTMixerIoctl()`, and `FalconMixerIoctl()`. `machTT` and `machFalcon` populate the subsystem callback table consumed by the shared core.

Dependencies: Atari platform registers (`tt_dmasnd`, `st_mfp`, YM, microwire), OSS soundcard ioctls, shared dmasound globals/types from `dmasound.h`, and low-level helpers from the unseen `dmasound_core.c`.

Integration role: platform backend for the shared OSS dmasound core. It provides memory allocation, IRQ init/cleanup, hardware init/silence, format/volume/tone/gain control, playback kick logic, mixer ioctl handling, and state reporting.

Risks: conversion code is large, duplicated by format, and very stateful (`expand_bal`, `expand_data`), so subtle bugs would be format/rate dependent. Queue logic uses shared globals and IRQ masking with comments describing race-prone behavior; maintenance risk is high. Falcon and TT diverge in supported formats, stereo rules, and mixer semantics, increasing conditional complexity.

Study notes: the file is easiest to understand in layers: conversion routines, low-level hardware control, queue/IRQ scheduler, then mixer/ioctl glue. The comments around `AtaPlay()` and `AtaInterrupt()` are important because `write_sq.active` is overloaded with hardware scheduling state, not just a boolean.
