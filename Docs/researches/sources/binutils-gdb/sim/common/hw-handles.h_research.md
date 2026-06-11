# Research: sources/binutils-gdb/sim/common/hw-handles.h

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/hw-handles.h`
- Purpose: exposes the handle mapping API.
- Important symbols: conversion/add/remove functions for both instance and device handles.
- Dependencies/integration: consumed by instance management and any code that needs to surface stable numeric handles to simulated firmware.
- Risks/study notes: the header is intentionally narrow; all handle semantics depend on the root-shared database in `hw-handles.c`.
