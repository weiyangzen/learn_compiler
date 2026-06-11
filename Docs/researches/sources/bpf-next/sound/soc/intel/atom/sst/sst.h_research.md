# Research: sources/bpf-next/sound/soc/intel/atom/sst/sst.h

Source group: `group-004357-02f13584ea08`
Grouped report: `Docs/researches/groups/group-004357-02f13584ea08_research.md`

## `sources/bpf-next/sound/soc/intel/atom/sst/sst.h`
- Purpose: Private internal header for the SST core driver.
- Important symbols: firmware/driver state enums (`SST_FW_LOADING`, `SST_RESET`, stream states), internal transport structs `sst_block`, `stream_info`, firmware image structs `sst_fw_header`/`fw_module_header`/`fw_block_info`, main driver context `struct intel_sst_drv`, and ops table `struct intel_sst_ops`.
- Dependencies: Included throughout `sound/soc/intel/atom/sst/*`. It ties together platform info from `asm/platform_sst_audio.h` with internal queues, locks, firmware buffers, and IPC state.
- Integration role: Describes the SST core’s internal object model: one driver context, per-stream state array, async block wait list, IPC dispatch list, firmware cache, and platform-specific ops.
- Risks: Very large shared state surface; many members are mutated across IRQ, workqueue, PM, and ALSA paths, so lock discipline is critical. Several helpers exported here return raw firmware-style results that callers must normalize.
- Study notes: This is the best reference for understanding which fields are authoritative for stream state, firmware state, mailbox locations, and suspend/resume bookkeeping.
