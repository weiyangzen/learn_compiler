# Research: sources/bpf-next/fs/ocfs2/dlm/dlmcommon.h

Source group: `group-003640-fa5feafd395d`
Grouped report: `Docs/researches/groups/group-003640-fa5feafd395d_research.md`

## `sources/bpf-next/fs/ocfs2/dlm/dlmcommon.h`
Central private header for OCFS2 DLM internals: core structs, message IDs, wire packet layouts, flags/state bits, helper inlines, and cross-module prototypes. It defines `struct dlm_ctxt`, `struct dlm_lock_resource`, `struct dlm_lock`, master-list/recovery/work-item types, all on-wire request/response payloads, and helpers for compatibility, cookie parsing, node iteration, and error mapping (`dlm_err_to_dlm_status()`). Integration-wise, this is the subsystem spine connecting DLM state machines to the cluster network layer and recovery/mastering logic. Study priorities are the state-bit combinations on lock resources, the packed migratable/wire structs and message numbering, and the distinction between caller-visible flags in `dlmapi.h` and internal-only extensions here.
