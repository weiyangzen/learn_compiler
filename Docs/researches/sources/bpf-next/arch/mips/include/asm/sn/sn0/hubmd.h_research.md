# Research: sources/bpf-next/arch/mips/include/asm/sn/sn0/hubmd.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/sn0/hubmd.h`
- Purpose: register and data-format definitions for the SN0 hub memory/directory subsystem: memory config, refresh, migration, directory/protection entries, MLAN, errors, LEDs, and perf counters.
- Important symbols: `MD_*` register offsets, DIMM size encodings, directory state/protection encodings, migration threshold helpers, and structured views of dir/mem/protocol error registers.
- Integration: central for memory controller bring-up, error decoding, page migration policy, and directory inspection/debugging.
- Risks/study notes: this is another firmware-grade ABI header. There are visible mistakes that merit caution: `MMCE_lONG_PACK_SHFT` case typo in `MMCE_LONG_PACK_MASK`, and `MLAN_PHI0_MASK` appears to shift by `MLAN_PHI1_SHFT` instead of `MLAN_PHI0_SHFT`.
