# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_smi_events.c

Source group: `group-001373-00f96d5ec406`
Grouped report: `Docs/researches/groups/group-001373-00f96d5ec406_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_smi_events.c`
Purpose: implements the KFD SMI event file descriptor path, with per-client event filtering, FIFO buffering, poll/read/write file ops, and helpers that format/report runtime GPU/SVM/process events to userspace.

Important symbols/configuration:
- `struct kfd_smi_client` stores the event mask, per-open `kfifo`, wait queue, originating `pid`, `suser` privilege bit, and `dev`.
- `KFD_MAX_KFIFO_SIZE` is the fixed client buffer cap; `kfd_smi_ev_write` updates the enabled event bitmask via `uint64_t`.
- `kfd_smi_ev_fops` exposes `poll`, `read`, `write`, `release` on an anon-inode FD created by `kfd_smi_event_open`.
- `kfd_smi_event_add` formats text messages into `KFD_SMI_EVENT_MSG_SIZE` buffers, then `add_event_to_kfifo` multicasts to subscribed clients.
- Event producers include reset, thermal throttling, VM fault, page fault, migration, queue eviction/restore, unmap, and process start/end helpers.

Dependencies:
- Linux core facilities: anon inodes, wait queues, polling, `kfifo`, spinlocks, RCU, `copy_{to,from}_user`.
- AMDGPU/KFD hooks: `amdgpu_reset_get_desc`, `amdgpu_dpm_get_thermal_throttling_counter`, VM task info lookup, KFD process lookup/refcounting.
- Event formatting and mask macros come from KFD UAPI/private headers.

Integration role:
- Bridges internal KFD/AMDGPU state changes to a textual userspace event stream.
- Several SVM paths in `kfd_svm.c` call these helpers for page fault, migration, queue restore, and GPU unmap observability.

Risks:
- `kfd_smi_ev_read` dequeues under lock before `copy_to_user`; a failed copy drops the event permanently.
- FIFO overflow only logs `pr_debug` and silently drops events.
- `kfd_smi_event_add` does not visibly clamp `len` before `kfifo_in`; correctness depends on message macros staying within `KFD_SMI_EVENT_MSG_SIZE`.
- `list_empty(&dev->smi_clients)` is checked without lock/RCU in `kfd_smi_event_add`; likely benign fast-path, but worth reviewing against list mutation rules.

Study notes:
- Follow `pid`/`suser` filtering in `kfd_smi_ev_enabled` to understand per-process vs privileged subscriptions.
- Queue restore reschedule events are emitted from delayed restore logic in SVM, so this file is also part of recovery telemetry.
