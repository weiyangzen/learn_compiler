# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen1/memory.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen1/memory.json`
Defines Zen 1 load/store, DTLB, table-walk, prefetch-dispatch, and halt-cycle events. Important symbols are `ls_locks.bus_lock`, `ls_dispatch.*`, `ls_stlf`, `ls_dc_accesses`, `ls_mab_alloc.*`, `ls_l1_d_tlb_miss.*`, `ls_tablewalker.*`, `ls_pref_instr_disp.*`, `ls_inef_sw_pref.*`, and `ls_not_halted_cyc`. It integrates into recommended TLB/cache metrics and provides raw memory-pipeline observability. Risks: DTLB encodings mix miss and reload semantics in a single family, and some counts are speculative while others are effectively retired or architectural. Study notes: the page-size splits include `32K`, which is a notable AMD-specific taxonomy difference from the Intel files.
