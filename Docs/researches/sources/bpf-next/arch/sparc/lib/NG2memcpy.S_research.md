# Research: sources/bpf-next/arch/sparc/lib/NG2memcpy.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/NG2memcpy.S`
Large Niagara-2 memcpy template using VIS, block loads/stores, and cache-initializing stores. Important pieces are the many FPU helper macros (`FREG_FROB`, `FREG_LOAD_n`, `FREG_MOVE_n`), configurable `STORE_ASI`, inline restore helpers under `#ifndef EX_RETVAL`, and the multi-threshold flow: big block path for `len >= 4*64`, medium aligned/unaligned paths, and small fallbacks. Dependencies include `visasm.h`, `asi.h`, `linux/linkage.h`, and CPU-specific ASIs; integration role is backing `NG2copy_*` and runtime patching. Risks: very high branch/macro complexity, VIS restore correctness, and heavy dependence on precise alignment math.
