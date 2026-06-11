# Research: sources/bpf-next/drivers/s390/char/tape_core.c

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/char/tape_core.c`
- Purpose: tape subsystem core for device lifetime, sysfs attributes, request queueing, synchronous/asynchronous I/O, interrupt dispatch, state changes, and module init/exit.
- Important symbols/config: global `tape_device_list`, `tape_assign_minor()`/`tape_remove_minor()`, `tape_generic_probe()`/`online()`/`offline()`/`remove()`, request execution path `tape_do_io*()` -> `__tape_start_request()` -> `__tape_do_irq()`, and long-busy handling via `lb_timeout`.
- Dependencies/integration/risks/study notes: this is the hub for `tape_char`, `tape_std`, and discipline modules; visible risks are high concurrency complexity, callback-null used as a completion sentinel, and brittle list/refcount interactions on removal/cancel paths. Two noteworthy code-study flags: `tape_assign_minor()` uses `tmp` after iteration in a way that deserves verification on empty lists, and `tape_init()` ignores return codes from several sub-inits.
