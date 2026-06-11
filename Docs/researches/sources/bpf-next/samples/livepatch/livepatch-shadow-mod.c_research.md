# Research: sources/bpf-next/samples/livepatch/livepatch-shadow-mod.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/livepatch/livepatch-shadow-mod.c`
- Purpose: intentionally buggy module that leaks memory from periodically allocated `dummy` objects, to be corrected/enhanced by the shadow livepatches.
- Key symbols: `dummy_alloc()` allocates a `dummy` plus a leaked `int *leak` that is never stored; delayed works `alloc_dwork` and `cleanup_dwork` periodically allocate and reap expired dummies from `dummy_list`; `dummy_check()` tests expiration.
- Dependencies/integration: target of `livepatch-shadow-fix1.c` and `livepatch-shadow-fix2.c`.
- Risks/study notes: comments accurately describe the bug surface; the key study value is that `dummy` layout is unchanged while livepatches add associated metadata externally.
