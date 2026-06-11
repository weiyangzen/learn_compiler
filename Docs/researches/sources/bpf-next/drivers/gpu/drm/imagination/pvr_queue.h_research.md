# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_queue.h

Source group: `group-001698-a0a011bfa226`
Grouped report: `Docs/researches/groups/group-001698-a0a011bfa226_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_queue.h`
Purpose: declares the queue, queue-fence, and queue-device public data structures plus the queue subsystem API.

Important symbols/configuration:
- `struct pvr_queue_fence_ctx` holds a fence context ID, seqno, and spinlock.
- `struct pvr_queue_cccb_fence_ctx` extends that with a single waiting `job` plus `job_lock`.
- `struct pvr_queue_fence` wraps `dma_fence` with backpointer to `struct pvr_queue` and async `release_work`.
- `struct pvr_queue` aggregates scheduler state, entity, queue type, active/idle list node, in-flight job count, CCCB fence context, job fence context, timeline UFO, `last_queued_job_scheduled_fence`, CCCB, FW register-state object, FW context offset, and callstack address.
- Public APIs cover job init/arm/push/cleanup, queue create/kill/destroy/process, and device-level init/reset hooks.

Dependencies:
- Requires DRM scheduler types, workqueues, `pvr_cccb`, and `pvr_device`.
- Relies on external definitions for `struct pvr_context`, `struct pvr_job`, and FW object types.

Integration role:
- This header is the shared contract for context code, job code, reset/power code, and FW event processing.
- The `struct pvr_queue` layout shows which state is visible across subsystem boundaries, especially queue lists and timeline UFO plumbing.

Risks:
- Correctness of `cccb_fence_ctx.job` depends on the external serialization guarantee called out in comments.
- Several fields are cross-subsystem coordination points (`node`, `in_flight_job_count`, `last_queued_job_scheduled_fence`); misuse elsewhere would break reset or combined-submit ordering.

Study notes:
- The header exposes enough structure for tight subsystem coupling; it is not a minimal opaque API.
- `last_queued_job_scheduled_fence` is the key state enabling ordering constraints between combined geometry and fragment submissions.
