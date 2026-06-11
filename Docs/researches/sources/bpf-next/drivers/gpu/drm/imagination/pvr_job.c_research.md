# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_job.c

Source group: `group-001697-ef3c2a5b58fc`
Grouped report: `Docs/researches/groups/group-001697-ef3c2a5b58fc_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_job.c`
- Purpose: job creation and submission pipeline: copy/process command streams, build FW command payloads by job type, resolve context/HWRT references, prepare sync dependencies, lock reservations, pair geometry/fragment jobs, and push work to scheduler queues.
- Important symbols/configuration: `create_job()`, `pvr_job_process_stream()`, the four `*_job_fw_cmd_init()` functions, `prepare_job_syncs()`, `prepare_job_resvs_for_each()`, `pvr_jobs_link_geom_frag()`, and `pvr_submit_jobs()`.
- Dependencies: ties together contexts, queues/scheduler, stream decoders, HWRT, GEM reservation objects, sync objects/fences, MMU flushing, and FW command structs from `pvr_rogue_fwif*`.
- Integration role: this is the bridge from ioctl job submission to scheduler-ready `struct pvr_job` objects with firmware command payloads and correct cross-object dependencies.
- Risks: many moving parts share lifetime and ordering constraints; geometry/fragment pairing mutates dependency structure and transfers KCCB-fence responsibility; job submission comments explicitly say everything after fence exposure “must succeed,” so late failures would be serious.
- Study notes: trace the submission phases in order: user copy -> job creation -> MMU flush -> sync dependency prep -> reservation locking -> geom/frag pairing -> reservation fence update -> queue push.
