# Research: sources/bpf-next/lib/dhry.h

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/dhry.h`
- Purpose: shared declarations and type definitions for the in-kernel Dhrystone benchmark.
- Important symbols: benchmark types (`Enumeration`, `Rec_Type`, `Arr_*`), globals `Int_Glob` and `Ch_1_Glob`, procedure/function prototypes, and entry point `int dhry(int n)`.
- Dependencies/configuration: no external kernel headers here; this is a standalone benchmark interface/header.
- Integration role: defines the data model used across `dhry_1.c`, `dhry_2.c`, and the module runner.
- Risks/study notes: large comment block is part benchmark provenance and part measurement methodology; visible API expects callers to treat `dhry()` as “iterations in, performance or errno out”.
