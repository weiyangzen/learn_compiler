# Research: sources/bpf-next/arch/m68k/ifpsp060/fskeleton.S

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/ifpsp060/fskeleton.S`
Motorola 68060 FPSP integration skeleton: defines OS call-out stubs (`_060_real_*`, `_060_fpsp_done`), public package entry veneers (`_060_fpsp_*`), a fixed-size 128-byte call-out table `_FP_CALL_TOP`, and finally includes the real package body via `#include "fpsp.sa"`. Dependencies are the surrounding OS handlers (`trap`, `_060_isp_done`, memory access helpers), and the main study note is that this file is both ABI glue and build container for the large external package, so the relative offsets in `_FP_CALL_TOP` are critical.
