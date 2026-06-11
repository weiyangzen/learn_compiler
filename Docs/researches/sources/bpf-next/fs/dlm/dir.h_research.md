# Research: sources/bpf-next/fs/dlm/dir.h

Source group: `group-003560-5ce17c3cb1c8`
Grouped report: `Docs/researches/groups/group-003560-5ce17c3cb1c8_research.md`

## `sources/bpf-next/fs/dlm/dir.h`
- Purpose: public interface for directory logic used by other DLM units.
- Important symbols: exports `dlm_hash2nodeid()`, `dlm_dir_nodeid()`, directory recovery entrypoints, and `dlm_copy_master_names()`.
- Dependencies: this header is minimal and assumes `struct dlm_ls`, `struct dlm_rsb`, and `struct list_head` are already visible from broader DLM headers.
- Integration role: lets `lock.c`, recovery code, and lockspace setup share a single directory API instead of open-coding hash/master ownership.
- Risks: no local invariants are documented here; callers need to know from implementation that `dlm_copy_master_names()` is stateful across messages.
- Study notes: use this as the directory surface map; most of the behavioral detail lives in `dir.c`.
