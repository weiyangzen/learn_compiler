# Research: sources/bpf-next/arch/mips/math-emu/sp_fdp.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/sp_fdp.c`
- Purpose: converts double precision to single precision.
- Important symbols: `ieee754sp_fdp()`, helper `ieee754sp_nan_fdp()`.
- Dependencies/integration: pulls in both SP and DP headers, uses DP classification/NaN quieting, then truncates/rounds mantissa into SP space through `ieee754sp_format()`.
- Risks: denormal DP inputs are declared unrepresentable in SP and forced to underflow/inexact. Legacy NaN mode performs an extra sanity reclassification step and may substitute `ieee754sp_indef()`.
- Study notes: widening conversions likely live in the mirror DP file subset not shown here.
