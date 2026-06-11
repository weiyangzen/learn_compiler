# Research: sources/bpf-next/sound/core/oss/linear.c

Source group: `group-004207-0fe6e008c964`
Grouped report: `Docs/researches/groups/group-004207-0fe6e008c964_research.md`

## `sources/bpf-next/sound/core/oss/linear.c`
- Purpose: PCM plugin for linear PCM format conversion, covering width, endian, and signedness adjustments.
- Important symbols: `struct linear_priv`, `do_convert()`, `linear_transfer()`, `init_data()`, builder `snd_pcm_plugin_build_linear()`.
- Integration: uses `snd_pcm_plugin_build()` infrastructure and channel area iteration from the OSS plugin layer.
- Key behavior: conversion stages through a temporary `u32`, calculates source/destination byte offsets and copy widths, optionally `swab32()`s, and flips sign bits when source and destination signedness differ.
- Risks: only supports linear formats with identical rate and channel count; correctness depends on accurate physical width and endian metadata from ALSA format helpers.
- Study notes: the offset math handles awkward packed/unpacked widths, including copying a narrower source into a wider destination or vice versa.
