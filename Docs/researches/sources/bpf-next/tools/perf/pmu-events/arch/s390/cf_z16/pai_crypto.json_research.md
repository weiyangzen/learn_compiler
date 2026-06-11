# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z16/pai_crypto.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z16/pai_crypto.json`
Purpose: z16 `PAI-CRYPTO` function-level cryptographic assist counters. Important symbols are thousands of explicit `EventName`s for instruction/function variants (`KM_*`, `KMC_*`, `KMA_*`, `KDSA_*`, `PCC_*`, `PCKMO_*`, `PRNO_*`) plus `CRYPTO_ALL`, all tagged with `Unit: "PAI-CRYPTO"`. Integration role is much finer-grained than `CPU-M-CF`, exposing specific assist-function completions. Risks/study notes: this file is effectively an ABI catalogue of assist functions; exact names and condition-code semantics matter more than broad categories.
