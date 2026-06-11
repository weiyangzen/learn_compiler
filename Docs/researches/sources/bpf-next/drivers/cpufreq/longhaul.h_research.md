# Research: sources/bpf-next/drivers/cpufreq/longhaul.h

Source group: `group-001217-4d2bbaffc30d`
Grouped report: `Docs/researches/groups/group-001217-4d2bbaffc30d_research.md`

## `sources/bpf-next/drivers/cpufreq/longhaul.h`
- Purpose: hardware definition header for the VIA Longhaul driver, containing MSR layouts plus multiplier and voltage lookup tables.
- Important symbols: `union msr_bcr2`, `union msr_longhaul`; multiplier decode/encode arrays for Samuel/Ezra/Ezra-T/Nehemiah families; `struct mV_pos` plus VRM 8.5/mobile VRM conversion tables.
- Dependencies/configuration: consumed entirely by `longhaul.c`; encodes CPU-family-specific ratio semantics and VID mappings that the driver uses to build cpufreq tables and voltage steps.
- Integration role: ABI-like source of truth for bitfields and table-driven translation between MSR encodings, human multipliers, and voltage positions.
- Risks: bitfield layout correctness is architecture/compiler-sensitive; many table entries use `-1` sentinels and reserved encodings, so callers must validate indexes carefully.
- Study notes: understand `mults[]` as “write encoding -> ratio” and `eblcr[]` as “read encoding -> ratio”; voltage tables map logical VID positions to millivolt values and back.
