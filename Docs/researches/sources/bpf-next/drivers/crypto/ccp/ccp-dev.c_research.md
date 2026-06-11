# Research: sources/bpf-next/drivers/crypto/ccp/ccp-dev.c

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/ccp/ccp-dev.c`
Purpose: version-agnostic CCP device manager, global device list, command queueing, queue-thread execution, RNG hooks, and suspend/resume coordination. Important symbols: module params `nqueues`/`max_devs`, device list and RR pointer, `ccp_present()`, `ccp_version()`, `ccp_enqueue_cmd()`, `ccp_cmd_queue_thread()`, `ccp_dev_init()/destroy()`, `ccp_dev_suspend()/resume()`. Dependencies: shared `ccp-dev.h` structures, SP device abstraction, per-version `ccp_vdata`. Integration role: owns software scheduling of generic `ccp_cmd`s onto hardware queues, backlog behavior, tasklet-based completion callback handoff, and device lifecycle around version-specific init/destroy. Risks/study notes: `ccp_enqueue_cmd()` return convention is async-centric (`-EINPROGRESS`, `-EBUSY`); backlog promotion is done via scheduled work; `atomic_inc_return(&dev_count) > max_devs` silently disables extra devices without decrement shown here.
