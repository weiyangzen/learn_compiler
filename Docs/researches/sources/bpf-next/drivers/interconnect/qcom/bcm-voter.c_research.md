# Research: sources/bpf-next/drivers/interconnect/qcom/bcm-voter.c

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/qcom/bcm-voter.c`
- Purpose: RPMh-side Bus Clock Manager vote aggregation and commit engine for Qualcomm modern NoCs.
- Important symbols/configuration: `struct bcm_voter` tracks a device node, commit/ws lists, and `tcs_wait`; `bcm_aggregate()` and `bcm_aggregate_mask()` convert per-node aggregates into BCM `vote_x/vote_y` bucket votes; `tcs_list_gen()` batches commands by VCD and payload limits; `qcom_icc_bcm_voter_commit()` emits ACTIVE, then conditional WAKE/SLEEP RPMh batches and maintains the persistent wake/sleep delta list.
- Dependencies/integration: depends on `qcom_icc_bcm`/bucket metadata from unseen `icc-rpmh.h`, RPMh/TCS APIs, and DT phandles via `of_bcm_voter_get()`. RPMh SoC topology files attach BCM sets to node descriptors consumed elsewhere.
- Risks/study notes: commit semantics are subtle because only the last BCM in a VCD group carries the commit bit; batching logic exists specifically to avoid splitting a VCD group. `ws_list` persists across commits, so stale state handling is worth studying when debugging wake/sleep mismatches.
