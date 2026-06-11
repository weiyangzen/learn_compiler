# Research: sources/bpf-next/drivers/mtd/devices/powernv_flash.c

Source group: `group-002331-01860d2023c7`
Grouped report: `Docs/researches/groups/group-002331-01860d2023c7_research.md`

## `sources/bpf-next/drivers/mtd/devices/powernv_flash.c`
- Purpose: OPAL-backed MTD abstraction for PowerNV platform PNOR flash, delegating read/write/erase to asynchronous firmware calls.
- Important symbols: `powernv_flash_async_op()` acquires an OPAL async token, submits `opal_flash_*` requests, waits for completion, translates OPAL return codes, and handles interruption carefully; `powernv_flash_set_driver_info()` populates geometry from OF properties `ibm,flash-block-size` and `reg`.
- Dependencies: OPAL firmware async API, platform device/OF, MTD core.
- Integration role: Hides platform firmware transport details behind a normal MTD NOR interface so userspace/kernel tooling can access PNOR uniformly.
- Risks/study notes: buffer lifetime matters during interrupted async ops, and the code deliberately waits synchronously before returning `-EINTR` to avoid OPAL touching freed memory; mutual exclusion is delegated to OPAL, so `OPAL_BUSY` is surfaced as a non-success condition that may indicate external firmware activity.
