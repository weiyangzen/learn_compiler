# Research: sources/bpf-next/net/mptcp/mib.h

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mptcp/mib.h`
- Purpose: declares MPTCP MIB counter IDs, storage shape, and inline increment/decrement helpers.
- Important symbols/config: `enum linux_mptcp_mib_field` is the canonical metric index list; `struct mptcp_mib` wraps the per-CPU counter array; `MPTCP_ADD_STATS`, `MPTCP_INC_STATS`, `__MPTCP_INC_STATS`, and `MPTCP_DEC_STATS` all guard against unallocated stats.
- Dependencies: SNMP macros from `<net/inet_common.h>` and per-net `mptcp_statistics`.
- Integration role: shared metrics contract used throughout `ctrl.c`, `options.c`, `pm.c`, and elsewhere.
- Risks/study notes: enum ordering matters because it indexes both storage and the name table in `mib.c`; comments on many entries are the best concise semantic reference for what each counter means.
