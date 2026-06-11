# Research: sources/bpf-next/drivers/gpu/nova-core/gsp/cmdq/continuation.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/gsp/cmdq/continuation.rs`
- Purpose: support for splitting oversized GSP commands into an initial command plus continuation records.
- Important symbols: `MAX_CMD_SIZE`, `ContinuationRecords`, `ContinuationRecord`, `SplitState`, `SplitCommand`, and KUnit tests `nova_core_gsp_continuation`.
- Dependencies: `CommandToGsp`, `MsgFunction::ContinuationRecord`, `SBufferIter`, queue size limit from GSP FW bindings.
- Integration role: transparent helper used by `CmdqInner::send_command` when a command payload exceeds one queue element.
- Risks: splitting copies the entire variable payload into temporary vectors first; large commands incur allocation/copy overhead. Only variable payload is split; command header remains in the first element.
- Study notes: tests are useful because they show the intended size boundaries and continuation counts.
