# Research: sources/bpf-next/drivers/i2c/busses/i2c-designware-amdpsp.c

Source group: `group-001908-b28d1be442a8`
Grouped report: `Docs/researches/groups/group-001908-b28d1be442a8_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-designware-amdpsp.c`
- Purpose: adds AMD PSP-based arbitration/locking for DW I2C buses shared with platform firmware.
- Important symbols/configuration: global state tracks one managed bus (`psp_i2c_dev`, `psp_i2c_access_count`, reservation timer, mailbox failure latch); `psp_send_i2c_req()` retries acquire/release requests; `i2c_dw_amdpsp_probe_lock_support()` installs adapter lock ops plus internal `acquire_lock`/`release_lock`.
- Dependencies: depends on PSP mailbox/doorbell APIs, PCI root-device probing for platform generation selection, workqueues, and DW core lock hooks.
- Integration role: this is not a standalone adapter driver; it augments a DW instance so both adapter-level bus locking and controller-internal accesses honor PSP arbitration.
- Risks: implementation is intentionally global and accepts only one bound instance; on mailbox failure it permanently falls back to “assume host owns the bus”, prioritizing availability over strict arbitration; deferred release timing (`PSP_I2C_RESERVATION_TIME_MS`) means ownership can intentionally outlive a single transfer.
