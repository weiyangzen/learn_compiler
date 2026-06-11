# Research: sources/bpf-next/drivers/remoteproc/ti_sci_proc.h

Source group: `group-003138-880ae9e01c4a`
Grouped report: `Docs/researches/groups/group-003138-880ae9e01c4a_research.md`

## `sources/bpf-next/drivers/remoteproc/ti_sci_proc.h`
- Purpose: thin helper layer wrapping TI-SCI processor-control operations for remoteproc consumers.
- Important symbols: `struct ti_sci_proc` stores TI-SCI handle, proc ops, device, processor ID, and host ID. Inline helpers cover discovery (`ti_sci_proc_of_get_tsp()`), lifecycle (`request`, `release`, `handover`), configuration (`set_config`, `set_control`), and status reads (`get_status`).
- Dependencies/config: depends on `linux/soc/ti/ti_sci_protocol.h` and DT property `ti,sci-proc-ids` with two cells: processor ID and host ID.
- Integration role: acts as the abstraction used by TI remoteproc drivers like `ti_k3_r5_remoteproc.c` so they do not call raw TI-SCI proc ops directly.
- Risks/study notes: logic is intentionally minimal; failures are mostly propagated with logging. The header assumes the DT tuple is present and correct, so bad firmware data becomes early probe failure.
