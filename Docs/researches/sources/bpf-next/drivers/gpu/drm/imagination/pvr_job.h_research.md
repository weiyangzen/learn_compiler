# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_job.h

Source group: `group-001697-ef3c2a5b58fc`
Grouped report: `Docs/researches/groups/group-001697-ef3c2a5b58fc_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_job.h`
- Purpose: declares the scheduler job object and small PM/lifetime helpers.
- Important symbols/configuration: `struct pvr_job` fields for scheduler base, refs, job type/id, optional paired job, CCCB/KCCB/done fences, owning context/device, FW command payload, optional HWRT, and PM reference state.
- Dependencies: uses DRM scheduler types, GEM, PM helpers, and forward declarations for context/device/file/HWRT/queue.
- Integration role: shared job representation used by submission code and queue/scheduler code elsewhere. The `paired_job` contract is central for geometry+fragment atomic FW submission.
- Risks: header comment says `@cccb_fence` but field text in struct spells `cccb_fence`; PM helpers rely on callers never double-release or bypass `has_pm_ref`.
- Study notes: this file is the quickest way to understand what the scheduler must carry per submitted workload and how render jobs differ from compute/transfer via optional `hwrt` and pairing.
