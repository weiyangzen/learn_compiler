# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_debug.h

Source group: `group-002487-5231410be7ef`
Grouped report: `Docs/researches/groups/group-002487-5231410be7ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_debug.h`
- Purpose: small debug/logging interface: debug-mask enum, forward declaration of `i40e_hw_to_dev`, and convenience macros.
- Important symbols: `enum i40e_debug_mask`, `hw_dbg`, `hw_warn`, `i40e_debug`.
- Dependencies/integration: used by other driver code to gate `dev_info` logging on `hw->debug_mask`.
- Risks/study notes: `i40e_debug(h, m, s, ...)` checks `(h)->debug_mask` but logs with `i40e_hw_to_dev(hw)`, using literal `hw` instead of macro parameter `h`. It works only when the caller’s variable is actually named `hw`; that is a brittle macro bug.
