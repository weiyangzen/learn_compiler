# Research: sources/bpf-next/drivers/misc/hpilo.h

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/hpilo.h`
- Purpose: hardware/driver contract for HP iLO queues, channel control blocks, doorbells, FIFO entry encoding, and per-device/per-fd state.
- Important symbols/configuration: `struct ilo_hwinfo`, `struct ccb`, `struct ccb_data`, `struct fifo`; queue sizing constants like `NR_QENTRY`, `L2_QENTRY_SZ`, `ONE_DB_SIZE`; FIFO entry field masks and helpers; documented lock ordering (`open_lock` -> `alloc_lock` -> `fifo_lock`).
- Dependencies/integration: consumed throughout `hpilo.c` to map descriptor memory, interpret queue entries, and coordinate opens/closes/IRQ handling.
- Risks/study notes: this is effectively an ABI header for the in-memory queue format. Any change to structure size/alignment or bitfield constants would break hardware interaction.
