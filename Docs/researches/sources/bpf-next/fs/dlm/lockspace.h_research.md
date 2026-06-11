# Research: sources/bpf-next/fs/dlm/lockspace.h

Source group: `group-003560-5ce17c3cb1c8`
Grouped report: `Docs/researches/groups/group-003560-5ce17c3cb1c8_research.md`

## `sources/bpf-next/fs/dlm/lockspace.h`
- Purpose: small public header for lockspace lifecycle and lookup functions.
- Important symbols: `DLM_LSFL_FS`, init/exit functions, the three lockspace lookup helpers, `dlm_put_lockspace()`, `dlm_stop_lockspaces()`, and `dlm_new_user_lockspace()`.
- Dependencies: relies on external DLM/UAPI types like `dlm_lockspace_t` and `struct dlm_lockspace_ops`.
- Integration role: exposes the minimal lockspace management API to the rest of the subsystem without pulling in `lockspace.c` internals.
- Risks: only `dlm_new_user_lockspace()` is declared here in this subset, while `dlm_new_lockspace()` is implemented in `lockspace.c`; callers outside the prompt may include a different declaration path.
- Study notes: treat this as the narrow creation/lookup contract; the real semantics are in `lockspace.c` and `dlm_internal.h`.
