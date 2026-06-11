# Research: sources/bpf-next/include/soc/fsl/dpaa2-global.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/fsl/dpaa2-global.h`
Describes DPAA2 dequeue result/SCN layout via `struct dpaa2_dq` and provides inline parsers for flags, sequence numbers, queue IDs, counts, FQD context, embedded FDs, and congestion SCN state. It depends on `dpaa2-fd.h`.

Integration role is the receive/notification side companion to `dpaa2-fd.h`. Risks are union-based view selection and the fact that some fields are valid only when particular status bits are set (`VALIDFRAME`, `ODPVALID`). Study note: one comment line has a stray leading `i`, but the code intent is clear.
