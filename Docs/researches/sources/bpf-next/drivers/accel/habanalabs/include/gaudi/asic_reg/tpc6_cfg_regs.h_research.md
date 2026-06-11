# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc6_cfg_regs.h

Source group: `group-000999-cc638b7a681a`
Grouped report: `Docs/researches/groups/group-000999-cc638b7a681a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc6_cfg_regs.h`
Auto-generated raw register map for `TPC6_CFG`. Like TPC4/TPC5 CFG, it is a constant table for one accelerator instance.

Important symbols/configuration:
- Contains the same repeated tensor programming banks for kernel and QM contexts, with 16 tensor slots each and 5 dimensions per slot.
- Exposes the same higher-level control areas: sync object messaging, kernel base/TID/config/id, `SRF_0..31`, status/protection/semaphore/flags, TPC command/execute/stall, cache/rate limits, interrupts, LUT bases, debug memory, inflight counters, and MBIST registers.
- Base addresses start at `0xF86400`, continuing the +`0x400000` per-instance progression from TPC4 and TPC5.

Dependencies/integration role:
- Used by low-level Gaudi driver code to program TPC6 MMIO registers.
- Requires external knowledge for field encoding; this header is only address metadata.

Risks:
- Repetition and identical naming patterns across instances make cross-instance confusion a primary maintenance hazard.
- Hardware-facing typos in macro names must remain intact for source compatibility.
- No reset values, access widths, or side-effect semantics are visible.

Study notes:
- This header confirms a highly regular TPC CFG register template across instances 4, 5, and 6.
- Research effort is better spent on shared programming patterns than on per-instance differences, since only the address block shifts here.
