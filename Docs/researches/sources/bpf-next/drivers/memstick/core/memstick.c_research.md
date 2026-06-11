# Research: sources/bpf-next/drivers/memstick/core/memstick.c

Source group: `group-002277-bbf4fdccc7d7`
Grouped report: `Docs/researches/groups/group-002277-bbf4fdccc7d7_research.md`

## `sources/bpf-next/drivers/memstick/core/memstick.c`
- Purpose: MemoryStick core bus implementation, host/card lifecycle management, request orchestration, protocol bootstrap, sysfs exposure, and driver registration.
- Important symbols: global `cmd_retries` module parameter; `memstick_bus_type` and `memstick_host_class`; request helpers `memstick_init_req()` / `memstick_init_req_sg()`; host APIs `memstick_alloc_host()`, `memstick_add_host()`, `memstick_remove_host()`; protocol bootstrap handlers `h_memstick_set_rw_addr()` and `h_memstick_read_dev_id()`; media detection work item `memstick_check()`.
- Dependencies: Linux device model, workqueues, runtime PM, IDR, completions, and `linux/memstick.h` definitions for host/card/request structures and protocol constants.
- Integration role: host-controller drivers plug in by allocating a `memstick_host`, implementing callbacks like `request` and `set_param`, then adding the host. Card drivers register on the custom `memstick` bus and match on device ID fields read during enumeration.
- Risks: request retry logic in `memstick_next_req()` is subtle and mutates the previous request’s error/status in place; detection/rescan runs in a single global workqueue and uses timeouts for synchronous bootstrap; card probing temporarily swaps `host->card`, so state handling depends on careful locking in `memstick_check()`.
- Study notes: the bus model is minimal but nontrivial: enumeration is done by issuing protocol requests through the host callback path, then registering a `struct device` only after ID discovery. The suspend/resume story is host-centric, with optional unsafe resume controlled from Kconfig.
