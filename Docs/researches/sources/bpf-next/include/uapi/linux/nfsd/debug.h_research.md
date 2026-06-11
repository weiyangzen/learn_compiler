# Research: sources/bpf-next/include/uapi/linux/nfsd/debug.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/nfsd/debug.h`
Purpose: nfsd debug flag definitions. Important symbols: `NFSDDBG_*`, `NFSDDBG_ALL`, `NFSDDBG_NOCHANGE`; depends on generic sunrpc debug header. Integration role: shared flag values for turning on per-area server debugging. Risks/study notes: pure constants but externally visible through debug knobs.
