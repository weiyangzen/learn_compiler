# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-ctrls-request.c

Source group: `group-002271-8bf902a67c87`
Grouped report: `Docs/researches/groups/group-002271-8bf902a67c87_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-ctrls-request.c`
- Purpose: Request API support for V4L2 controls. It clones handler state into per-request control handlers, binds them to `media_request` objects, applies queued request controls, and preserves completed-request values for later reads.
- Important symbols: `v4l2_ctrl_handler_init_request()`, `v4l2_ctrl_request_hdl_find()`, `v4l2_g_ext_ctrls_request()`, `try_set_ext_ctrls_request()`, `v4l2_ctrl_request_complete()`, `v4l2_ctrl_request_setup()`, plus internal binding helpers and `req_ops`.
- Dependencies: media request framework (`media_request_*`, `media_request_object_*`), core control internals from `v4l2-ctrls-priv.h`, and standard control handler allocation/free routines from `v4l2-ctrls-core.c`.
- Integration role: extends the normal ext-controls path with request-scoped control snapshots. `v4l2-ctrls-api.c` delegates request-valued get/set operations here when `cs->which == V4L2_CTRL_WHICH_REQUEST_VAL`.
- Risks: lifecycle management is the hard part. There are multiple handler instances per logical device, request states are strictly checked (`UPDATING`, `QUEUED`, `COMPLETE`), and allocation failures can surface later as missing completed-request control state. Locking spans both media request APIs and control handler locks.
- Study notes: track the two phases separately: setup/update (`try_set_ext_ctrls_request`, `v4l2_ctrl_request_setup`) and completion/readback (`v4l2_ctrl_request_complete`, `v4l2_g_ext_ctrls_request`). The request handler is a clone of the main handler’s refs, not a separate control definition set.
