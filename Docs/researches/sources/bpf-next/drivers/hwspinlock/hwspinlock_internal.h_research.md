# Research: sources/bpf-next/drivers/hwspinlock/hwspinlock_internal.h

Source group: `group-001900-f9823a0e8e74`
Grouped report: `Docs/researches/groups/group-001900-f9823a0e8e74_research.md`

## `sources/bpf-next/drivers/hwspinlock/hwspinlock_internal.h`
Private framework header defining the backend contract and in-memory model. It declares `struct hwspinlock_ops`, `struct hwspinlock`, `struct hwspinlock_device`, and `hwlock_to_id()`, and is included by the core and all platform drivers. Integration role is ABI-internal rather than userspace-facing: it is the shared contract between the generic core and vendor backends. Study note: the documented `trylock()` semantics are strict (`0` fail, true success), which matters when auditing backend return values against core expectations.
