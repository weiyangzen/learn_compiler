# Research: sources/bpf-next/drivers/platform/olpc/olpc-ec.c

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/olpc/olpc-ec.c`
- Purpose: Generic OLPC EC framework that serializes EC commands, exposes helper APIs, manages suspend coordination, and registers a DCON regulator/debugfs.
- Key symbols: global singleton registration via `olpc_ec_driver_register()`; command path `olpc_ec_cmd()` -> queue -> `olpc_ec_worker()` -> transport `ec_driver->ec_cmd`; wakeup helpers `olpc_ec_wakeup_{set,clear}`, `olpc_ec_mask_write()`, `olpc_ec_sci_query()`.
- Dependencies: platform driver `"olpc-ec"`, regulator API, debugfs, exported `<linux/olpc-ec.h>` command constants, transport callbacks supplied by another driver.
- Integration role: transport drivers register `struct olpc_ec_driver`; this module instantiates runtime state, probes EC firmware revision, exports synchronous command helpers to other kernel users, and hooks suspend/resume PM ops.
- Risks: heavy reliance on global singletons (`ec_driver`, `ec_priv`); `olpc_ec_cmd()` waits indefinitely for completion and assumes transport handles timeouts; suspend races are partially mitigated by `ec->suspended` but not by draining queued work.
- Study notes: version `>= 0x5f` flips SCI mask/query ABI from 8-bit to big-endian 16-bit; debugfs `cmd` file is effectively a raw EC command injector.
