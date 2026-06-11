# Research: sources/bpf-next/drivers/gpu/host1x/channel.c

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/channel.c`
Owns channel allocation and lifetime: initializes the channel pool, allocates/free-tracks channels with a bitmap, exposes refcount helpers, and routes `host1x_job_submit()` into hardware-specific submit ops. Important symbols are `host1x_channel_list_init/free`, `host1x_channel_request()`, `host1x_channel_get_index()`, and `release_channel()`, with dependencies on `dev.h`, `job.h`, and CDMA init/deinit. Integration role: bridge from client-visible channel handles to per-channel CDMA state. Risk/study note: allocation bitmap and `kref` must stay consistent; failure paths clear the bitmap but do not undo any partial hardware init beyond what callers tolerate.
