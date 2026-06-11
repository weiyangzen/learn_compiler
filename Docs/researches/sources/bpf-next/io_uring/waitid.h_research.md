# Research: sources/bpf-next/io_uring/waitid.h

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/waitid.h`
- Purpose: declarations and async wrapper struct for `waitid`.
- Important symbols: `struct io_waitid_async`, prep/issue/cancel/remove-all declarations.
- Dependencies/integration: shared with cancel/exit-related core logic.
- Risks/study notes: the exported remove-all API shows waitid requests participate in task/ring-wide cancellation sweeps.
