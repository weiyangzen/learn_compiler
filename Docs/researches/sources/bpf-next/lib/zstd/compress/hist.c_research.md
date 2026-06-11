# Research: sources/bpf-next/lib/zstd/compress/hist.c

Source group: `group-003990-390d31e642d9`
Grouped report: `Docs/researches/groups/group-003990-390d31e642d9_research.md`

## `sources/bpf-next/lib/zstd/compress/hist.c`
- Purpose: histogram counting implementation for byte alphabets, including simple scalar counting and a faster workspace-based parallelized variant.
- Important symbols/configuration: `HIST_add()`, `HIST_count_simple()`, `HIST_count_parallel_wksp()`, `HIST_countFast_wksp()`, `HIST_count_wksp()`, and exported `HIST_isError()`.
- Dependencies: `mem.h` for `MEM_read32`, `debug.h`, `error_private.h`, `hist.h`, and `zstd_deps.h` transitively for memory ops.
- Integration role: foundational pre-pass for FSE and HUF compression. Symbol counts drive table-log selection, normalization, and incompressibility heuristics.
- Risks: “Fast”/simple variants trust input symbol bounds and may overrun if `*maxSymbolValuePtr` is too small. Workspace APIs require 4-byte alignment and exact minimum size. The parallel path is specialized for 256-symbol byte alphabets.
- Study notes: the optimized path splits counts into four 256-entry tables and processes 16 bytes per iteration via cached 32-bit loads, then merges counts to reduce contention and improve OoO execution.
