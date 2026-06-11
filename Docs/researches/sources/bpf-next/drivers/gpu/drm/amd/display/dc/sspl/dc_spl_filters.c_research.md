# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_filters.c

Source group: `group-001446-f2faa0a76c90`
Grouped report: `Docs/researches/groups/group-001446-f2faa0a76c90_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_filters.c`
- Purpose: small utility for coefficient-format conversion.
- Important symbols: `convert_filter_s1_10_to_s1_12`.
- Dependencies: `NUM_PHASES_COEFF` and SPL types from `dc_spl_filters.h`.
- Integration role: bridges generated filter assets stored in S1.10 format to the S1.12 form expected by some programming paths.
- Risks: conversion is a simple `* 4` multiply with no saturation logic; correctness depends on input tables already fitting the wider format.
- Study notes: this is a pure numeric helper; all policy sits elsewhere.
