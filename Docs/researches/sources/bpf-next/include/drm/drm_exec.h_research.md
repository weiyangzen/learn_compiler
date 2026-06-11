# Research: sources/bpf-next/include/drm/drm_exec.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_exec.h`
Introduces `drm_exec`, a wound/wait-based GEM object locking context for multi-object operations. Key pieces are the flags (`DRM_EXEC_INTERRUPTIBLE_WAIT`, `DRM_EXEC_IGNORE_DUPLICATES`), object array bookkeeping, contention tracking, object iteration macros, and the retry-loop macros `drm_exec_until_all_locked()` / `drm_exec_retry_on_contention()`. It depends on `ww_mutex` and GEM object types, and integrates into command submission or memory-management paths that must acquire many reservation locks safely. Risk/study point: the retry macros encode control flow with local labels/jump pointers, so correctness depends on using them exactly as intended.
