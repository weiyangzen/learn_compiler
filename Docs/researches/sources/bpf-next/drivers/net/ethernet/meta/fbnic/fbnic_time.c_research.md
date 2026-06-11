# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_time.c

Source group: `group-002586-cac561405554`
Grouped report: `Docs/researches/groups/group-002586-cac561405554_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_time.c`
- Purpose: NIC PTP/PHC implementation plus software expansion of truncated 40-bit datapath timestamps into 64-bit nanoseconds.
- Important symbols/config: `FBNIC_TS_HIGH_REFRESH_JIF` defines periodic refresh cadence for cached high bits; `fbnic_ptp_info` implements `adjfine`, `adjtime`, `gettimex64`, `settime64`, and aux work; `fbnic_ptp_reset()` initializes free-running counter/addend/output behavior.
- Dependencies/integration: uses `fbnic_rd32/wr32`, `struct fbnic_net` fields `time_high/time_offset/time_seq`, and Linux PTP worker/clock APIs; `fbnic_time_start/stop()` are called from open/stop paths.
- Risks/study notes: correctness depends on periodic refresh staying ahead of 40-bit wrap and on lock/seqcount discipline around `time_offset`. `fbnic_ptp_fresh_check()` only warns on refresh stalls; it does not self-heal timestamp ambiguity.
