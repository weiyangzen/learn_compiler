# Research: sources/bpf-next/drivers/i2c/i2c-core.h

Source group: `group-001917-917248caca0d`
Grouped report: `Docs/researches/groups/group-001917-917248caca0d_research.md`

## `sources/bpf-next/drivers/i2c/i2c-core.h`
- Purpose: internal header exposing shared core globals, feature stubs, and inline helpers for locking and suspended-adapter checks.
- Important symbols: `__i2c_board_lock`, `__i2c_board_list`, `__i2c_first_dynamic_bus_num`; `i2c_in_atomic_xfer_mode()`, `__i2c_lock_bus_helper()`, `__i2c_check_suspended()`.
- Configuration/data flow: ACPI, ACPI OpRegion, OF, and SMBus-alert support are compiled behind `CONFIG_*`/`IS_ENABLED()` guards with inline no-op stubs when absent.
- Dependencies: kernel config, rwsem, adapter bus locks, and the external subsystems named by the stubs.
- Integration role: included by the split core implementation files to keep cross-file internal contracts consistent.
- Risks: the atomic-transfer heuristic depends on system state and preemptibility/IRQ state; callers relying on these helpers must understand they can return `-EAGAIN` instead of sleeping.
- Study notes: this file is the quickest map of optional I2C core subfeatures and where adapter suspend/atomic behavior is enforced.
