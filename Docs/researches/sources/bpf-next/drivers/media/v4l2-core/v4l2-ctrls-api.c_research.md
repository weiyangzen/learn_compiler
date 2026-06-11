# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-ctrls-api.c

Source group: `group-002271-8bf902a67c87`
Grouped report: `Docs/researches/groups/group-002271-8bf902a67c87_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-ctrls-api.c`
- Purpose: userspace-facing V4L2 controls API implementation for `VIDIOC_G/S/TRY_EXT_CTRLS`, legacy `G/S_CTRL`, control queries, menu queries, control-event subscription, and poll support.
- Important symbols: `prepare_ext_ctrls()`, `v4l2_g_ext_ctrls_common()`, `try_set_ext_ctrls_common()`, `v4l2_g_ctrl()`, `v4l2_s_ctrl()`, `v4l2_query_ext_ctrl()`, `v4l2_querymenu()`, `v4l2_ctrl_subscribe_event()`, `v4l2_ctrl_poll()`. Helper type `struct v4l2_ctrl_helper` encodes cluster traversal state.
- Dependencies: private helpers from `v4l2-ctrls-priv.h`, especially `find_ref_lock()`, `cur_to_new()`, `new_to_req()`, `try_or_set_cluster()`, request-specific wrappers in `v4l2-ctrls-request.c`, plus V4L2 event and device infrastructure.
- Integration role: this is the main policy layer above the core control engine. It validates request shape, groups clustered controls, handles `which` selectors (current/default/request/min/max), copies payloads to/from userspace, and reports partial-failure position through `error_idx`.
- Risks: clustering behavior is subtle. `error_idx` semantics are best-effort rather than fully atomic, and pointer/dynamic-array controls can return `-ENOSPC`, `-EFAULT`, or `-ENOMEM` based on payload sizing and allocation state. Request-valued reads and volatile controls have special paths that are easy to misread.
- Study notes: read in order: userspace copy helpers (`ptr_to_user`, `user_to_new`) -> `prepare_ext_ctrls()` cluster bookkeeping -> `v4l2_g_ext_ctrls_common()` and `try_set_ext_ctrls_common()`. Legacy `G/S_CTRL` is deliberately limited to scalar integer-like controls.
