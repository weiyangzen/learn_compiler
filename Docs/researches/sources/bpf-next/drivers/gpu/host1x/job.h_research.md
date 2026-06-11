# Research: sources/bpf-next/drivers/gpu/host1x/job.h

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/job.h`
Defines the visible job command pieces: `host1x_job_gather`, `host1x_job_wait`, `host1x_job_cmd`, and unpin metadata, plus `host1x_job_dump()`. Integration role: this is the local command-stream vocabulary consumed by pin/submit logic. Study note: the full `struct host1x_job` lives elsewhere; this header only exposes the command payload slices.
