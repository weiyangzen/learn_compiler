# Research: sources/bpf-next/drivers/w1/w1_family.c

Source group: `group-003511-821960f945a0`
Grouped report: `Docs/researches/groups/group-003511-821960f945a0_research.md`

## `sources/bpf-next/drivers/w1/w1_family.c`
Purpose: registry for W1 family drivers keyed by family ID. Important logic is duplicate rejection in `w1_register_family()`, reconnecting previously default-bound slaves when a new family appears, and waiting for `refcnt` to drain in `w1_unregister_family()`. Dependencies are the global `w1_flock`, family list, and `w1_reconnect_slaves()`. Integration role: dynamic binding layer that lets family modules load/unload independently of discovered devices. Study note: unregister waits indefinitely with signal flushing while references remain, so leaked family refs would stall module removal.
