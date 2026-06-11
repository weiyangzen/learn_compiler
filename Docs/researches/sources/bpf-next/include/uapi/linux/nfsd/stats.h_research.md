# Research: sources/bpf-next/include/uapi/linux/nfsd/stats.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/nfsd/stats.h`
Purpose: tiny nfsd stats-related UAPI header. Important symbols: `NFSD_USAGE_WRAP`; dependency on `linux/nfs4.h` is only for broader nfsd context. Integration role: documents wrap interval for thread usage accounting. Risks/study notes: minimal surface, but consumers should treat wrap behavior as fixed ABI.
