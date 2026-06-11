# Research: sources/bpf-next/arch/xtensa/Kconfig

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/Kconfig`
Purpose: main Xtensa architecture configuration matrix covering CPU variants, MMU/SMP/ABI/platform choices, memory layout, and optional features.
Key pieces: `XTENSA` selects broad kernel capabilities; variant choice drives `XTENSA_VARIANT_NAME`; platform choice drives boot defaults; ABI choices split kernel/user ABI; memory-map options define KSEG/XIP/vector behavior.
Integration/risk/study: this file defines most compile-time contracts consumed by the headers below; risks are interdependent options (`MMU`, `XIP_KERNEL`, custom variant flags, `HAVE_SMP`) and hardware-unsafe choices like fake NMI or wrong LCD/KSEG addresses.
