# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-io.h

Source group: `group-002809-527c3810df1b`
Grouped report: `Docs/researches/groups/group-002809-527c3810df1b_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-io.h`
- Purpose: public IO helper declarations plus small inline wrappers for bit set/clear, UMAC peripheral offset handling, and polling.
- Important symbols: `iwl_set_bit()`, `iwl_clear_bit()`, `iwl_write_prph()`, `iwl_umac_prph()`, `iwl_read/write_umac_prph*()`, `iwl_poll_umac_prph_bit()`.
- Dependencies: `iwl-devtrace.h` for trace declarations and `iwl-trans.h` for transport types and low-level bit-mask setter.
- Integration role: normalizes access to memory-mapped registers vs periphery vs UMAC-shifted periphery across device families, so callers can express logical register accesses without open-coding offset math.
- Risks/study notes: UMAC offset is runtime-configured through `trans->mac_cfg->umac_prph_offset`; wrong choice between raw PRPH and UMAC PRPH will silently hit a different address space on AX200+ families.
