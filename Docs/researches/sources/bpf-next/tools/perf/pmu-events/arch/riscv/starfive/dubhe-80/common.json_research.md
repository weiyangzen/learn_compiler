# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/starfive/dubhe-80/common.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/starfive/dubhe-80/common.json`
Purpose: Dubhe-80’s main vendor PMU table, spanning MMU/PTE cache, branch prediction, rename/decode backpressure, DTLB/cache/secondary-cache activity, and L2 prefetch behavior. Important symbols include `ACCESS_MMU_STLB`, `ROB_FLUSH`, `BTB_PREDICTION_MISS`, `REN_*_NORDY`, `LOAD_INS_MISS_DCACHE`, and `L2C_PF_*`, showing a fairly broad out-of-order core model. Integration is as a single “common” catalog rather than split instruction/memory/microarch files. Risks/study notes: descriptions are short and terminology-heavy (`SYNC_DEL_FETCH_G`, `OOD_FLUSH_LS_DEP`), so study should focus on event families and pipeline stages rather than names alone.
