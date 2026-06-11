# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_coresight.h

Source group: `group-001007-e7fbd4886a09`
Grouped report: `Docs/researches/groups/group-001007-e7fbd4886a09_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_coresight.h`
- Purpose: auto-generated enum indices for Gaudi2 debug/trace infrastructure, not MMIO addresses.
- Important symbols: five index spaces are defined: `gaudi2_debug_stm_regs_index`, `gaudi2_debug_etf_regs_index`, `gaudi2_debug_funnel_regs_index`, `gaudi2_debug_bmon_regs_index`, and `gaudi2_debug_spmu_regs_index`.
- Coverage: indices span TPC EML units, HMMUs, MME blocks, SMs, EDMAs, VDECs, PSOC/CPU/PMMU/ROT/KDMA, HBM memory controllers, and NIC debug blocks. `*_FIRST` and `*_LAST` delimit each domain for array sizing and iteration.
- Integration role: these enums are the contract for any array-of-registers or metadata tables used by coresight/debug code. They let code address “component N” symbolically without embedding raw integers.
- Dependencies: consumers need matching per-index tables elsewhere. This header alone does not define register addresses or layouts.
- Risks: ordering is the ABI here. Reordering or inserting values breaks any parallel array. Some families are intentionally asymmetric across domains, and `BMON` has non-monotonic suffix ordering in places (for example `_0, _1, _3, _2, _4`), so code must never infer structure from suffix names.
