# Research: sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_rf.h

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_rf.h`
- Purpose: RF type IDs, RF-register bit-width constants, the `struct zd_rf` vtable/state object, and prototypes for shared/per-chip RF logic.
- Important symbols: RF IDs like `AL2230_RF`, `AL7230B_RF`, `UW2453_RF`; `RF_RV_BITS`; `struct zd_rf` callbacks; `zd_rf_should_update_pwr_int()` and `zd_rf_should_patch_cck_gain()`.
- Dependencies/integration: included by chip and RF implementation files; the function-pointer contract defines how each RF backend plugs into generic chip code.
- Risks: `RF_CHANNEL(ch)` assumes 1-based hardware channels; bit-width constants feed USB RF write framing and must match hardware expectations.
- Study notes: `patch_cck_gain` and `update_channel_int` are policy bits that generic chip code consults after RF selection.
