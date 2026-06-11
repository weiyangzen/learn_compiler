# Research: sources/bpf-next/drivers/iio/frequency/admfm2000.c

Source group: `group-001944-d1a8052126d5`
Grouped report: `Docs/researches/groups/group-001944-d1a8052126d5_research.md`

## `sources/bpf-next/drivers/iio/frequency/admfm2000.c`
Platform/GPIO-only IIO driver for the ADMFM2000 dual microwave downconverter board, exposing per-channel `HARDWAREGAIN` and configuring signal routing plus digital step attenuators via GPIO arrays described in child firmware nodes. Core routines are `admfm2000_mode()` for mixer vs direct-IF routing, `admfm2000_attenuation()` for 5-bit DSA programming, and `admfm2000_channel_config()` which parses each child’s `reg`, `switch`, `attenuation`, and optional `adi,mixer-mode`; risks are the unconventional gain encoding using bitwise inversion of a 5-bit attenuation value, no readback from GPIO state beyond software cache, and dependence on exact child-node layout.
