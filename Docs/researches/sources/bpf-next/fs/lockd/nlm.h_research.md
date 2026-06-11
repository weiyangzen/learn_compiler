# Research: sources/bpf-next/fs/lockd/nlm.h

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/lockd/nlm.h`
- Purpose: protocol constant definitions for the Network Lock Manager wire protocol.
- Important symbols: offset maxima `NLM_OFFSET_MAX`, `NLM4_OFFSET_MAX`; status enum values `NLM_LCK_*` and v4-only extensions; RPC program number `NLM_PROGRAM`; procedure numbers `NLMPROC_*` including async message/result ops and share/free-all ops.
- Dependencies/configuration: `CONFIG_LOCKD_V4` governs extended status values; consumed by XDR tables, RPC dispatch, and status mapping code.
- Integration role: canonical protocol-number header shared across client, server, and generated XDR code.
- Risks: these constants are protocol ABI; mismatches with generated XDR specs or RPC tables would be severe.
- Study notes: use this header to decode the procedure arrays in `clntxdr.c` and `clnt4xdr.c`.
