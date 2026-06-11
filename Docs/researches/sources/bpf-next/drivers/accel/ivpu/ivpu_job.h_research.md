# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_job.h

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_job.h`
- Purpose: declares the in-kernel job and command-queue objects plus public job/abort/consumer entrypoints used by the rest of the IVPU driver.
- Important symbols: `struct ivpu_cmdq` holds queue BO, doorbell id, preemption buffers, priority, and legacy flag; `struct ivpu_job` is a flex-array object holding BO refs, completion fence, VPU command address, FW status, and optional preemption buffers.
- Dependencies: includes `ivpu_gem.h` for `struct ivpu_bo`; relies on `vpu_job_queue` layout from firmware API headers included transitively elsewhere.
- Integration role: central shared contract between submit, PM/recovery, and tracing code.
- Risks: `bos[]` uses `__counted_by(bo_count)`, so callers must size/fill correctly; `cmdq_id`/`job_id` are separate identifiers with different lifetimes.
- Study notes: function surface shows the main external hooks: ioctls, context abort/reset, job-done IPC setup, and global job abort.
