# Research: sources/bpf-next/arch/powerpc/perf/core-fsl-emb.c

Source group: `group-000838-a729f764ad4e`
Grouped report: `Docs/researches/groups/group-000838-a729f764ad4e_research.md`

## `sources/bpf-next/arch/powerpc/perf/core-fsl-emb.c`
Purpose: perf PMU core for Freescale embedded PMUs (e500/e6500 family style PMRs).

Important symbols/configuration: `struct cpu_hw_events` tracks one event per hardware counter slot; `ppmu` is the active `struct fsl_emb_pmu`; PMR accessors `read_pmc()/write_pmc()/write_pmlca()/write_pmlcb()` abstract per-counter control; core hooks are `fsl_emb_pmu_event_init/add/del/start/stop/read`, with overflow handling in `record_and_restart()` and `perf_event_interrupt()`.

Dependencies/integration: expects a family-specific `fsl_emb_pmu` descriptor providing counter counts, event translation, generic/cache maps, and restricted-counter rules. It reserves PMU interrupt hardware through `reserve_pmc_hardware()` and registers the raw `"cpu"` PMU.

Risks: counters are 32-bit and overflow math is wrap-based; counter allocation is top-down to preserve restricted-capable slots, so event placement policy matters; reads/writes happen with PMU disabled to emulate safe reconfiguration; there is explicit TODO debt around migrating unrestricted events off restricted-capable counters.

Study notes: this is the embedded counterpart to `core-book3s.c`, but much smaller: no MMCR constraint solver, no BHRB/EBB, and fewer dynamic modes.
