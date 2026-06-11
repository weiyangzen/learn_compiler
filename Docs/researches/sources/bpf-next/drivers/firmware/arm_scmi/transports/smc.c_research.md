# Research: sources/bpf-next/drivers/firmware/arm_scmi/transports/smc.c

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/transports/smc.c`
- Purpose: SMC/HVC SCMI transport over shared memory, with optional IRQ completion and optional atomic-mode locking.
- Important symbols: `struct scmi_smc`, shared-memory page/offset encoding macros, `smc_channel_lock_*`, `smc_chan_setup()`, `smc_send_message()`, `smc_mark_txdone()`, and `scmi_smc_desc`.
- Dependencies/integration/risk/study notes: depends on SMCCC, DT properties (`arm,smc-id`, optional `a2p` IRQ, `arm,scmi-smc-param`, Qualcomm-compatible cap-id placement), and shmem ops. Study the atomic-vs-mutex channel lock split and the assumption `sync_cmds_completed_on_ret = true`; if firmware violates that assumption, response timing behavior becomes fragile.
