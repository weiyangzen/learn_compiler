# Research: sources/bpf-next/drivers/regulator/regnl.h

Source group: `group-003130-91337f370f77`
Grouped report: `Docs/researches/groups/group-003130-91337f370f77_research.md`

## `sources/bpf-next/drivers/regulator/regnl.h`
- Purpose: tiny public header for regulator netlink event emission.
- Important symbol: `reg_generate_netlink_event(const char *reg_name, u64 event)` is the only declared API.
- Integration role: other regulator code can include this header to emit named regulator events without depending on the implementation unit directly.
- Dependency/ABI note: the visible interface carries only a string name and raw `u64` event mask/value; the event namespace, payload format, and listener contract are not defined here.
- Risks: without accompanying enums or comments, callers must know the expected `event` encoding from elsewhere, so this header alone is insufficient to infer netlink ABI semantics.
- Study notes: to understand actual userspace-visible behavior, the next step is finding the implementation and call sites of `reg_generate_netlink_event()`.
