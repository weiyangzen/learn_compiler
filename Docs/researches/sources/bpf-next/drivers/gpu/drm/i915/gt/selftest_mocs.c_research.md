# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_mocs.c

Source group: `group-001681-3cbfbf10d7e7`
Grouped report: `Docs/researches/groups/group-001681-3cbfbf10d7e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_mocs.c`
- Purpose: verifies MOCS and L3CC register tables are programmed as expected for kernel contexts, fresh contexts, and after resets.
- Important symbols/configuration: `struct live_mocs` stores expected tables and a scratch VMA. `live_mocs_init()` uses `get_mocs_settings()` to decide whether MOCS/L3CC tables exist. `read_regs()`, `read_mocs_table()`, and `read_l3cc_table()` build SRM reads into scratch memory. `check_mocs_engine()` compares readback against expected entries.
- Dependencies: MOCS table helpers/macros, engine PM, mock-style context creation, reset helpers, and spinner-based active-reset validation.
- Integration role: confirms that context setup and reset flows preserve memory object control state across engines and reset types. `intel_mocs_live_selftests()` skips entirely if no MOCS settings are present.
- Risks: some L3CC MMIO ranges are skipped through `mcr_range()` because CS reads cannot exercise CPU-side MCR routing; that leaves a deliberate blind spot. Reset tests differ for GuC vs non-GuC engines.
- Study notes: this file is a good example of using GPU-side register reads to validate per-engine programming state without direct CPU MMIO assumptions.
