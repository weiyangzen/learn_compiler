# Research: sources/bpf-next/drivers/mmc/core/sdio_bus.h

Source group: `group-002315-4bff6d8f1173`
Grouped report: `Docs/researches/groups/group-002315-4bff6d8f1173_research.md`

## `sources/bpf-next/drivers/mmc/core/sdio_bus.h`
Purpose: internal declarations for SDIO bus registration and function object lifecycle. Important symbols: `sdio_alloc_func()`, `sdio_add_func()`, `sdio_remove_func()`, `sdio_register_bus()`, `sdio_unregister_bus()`. Dependencies: only forward declarations. Integration role: keeps `sdio.c` and bus implementation loosely coupled. Risks: no behavioral documentation here; callers must know add/remove semantics from implementation. Study notes: this header is purely plumbing.
