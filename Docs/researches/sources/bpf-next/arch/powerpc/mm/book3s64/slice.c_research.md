# Research: sources/bpf-next/arch/powerpc/mm/book3s64/slice.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s64/slice.c`
- Purpose: hash-MMU “slice” allocator for user address space placement and per-slice page-size conversion, mainly for hugepage-aware mmap placement.
- Important symbols/config: `slice_get_unmapped_area()`, `slice_convert()`, `slice_find_area_*()`, `get_slice_psize()`, `slice_init_new_context_exec()`, `slice_is_hugepage_only_range()`. Disabled/short-circuited when `radix_enabled()`.
- Dependencies/integration: integrates with `mm->context` slice masks/packed size arrays, SLB flushing on conversion, hugepage file detection, and extended-context allocation. Architecture `arch_get_unmapped_area*()` delegates here only for hash mode.
- Risks: conversion is stateful and concurrent; `slice_convert_lock` protects psize metadata but not VMA policy generally. Fixed mappings can fail with `-EBUSY` if slice compatibility is wrong.
- Study notes: understand the mask vocabulary first: “good”, “compat”, “free”, “potential”. Most of the allocator logic is just set arithmetic over those masks.
