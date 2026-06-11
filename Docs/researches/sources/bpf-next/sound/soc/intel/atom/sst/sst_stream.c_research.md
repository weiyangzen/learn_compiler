# Research: sources/bpf-next/sound/soc/intel/atom/sst/sst_stream.c

Source group: `group-004357-02f13584ea08`
Grouped report: `Docs/researches/groups/group-004357-02f13584ea08_research.md`

## `sources/bpf-next/sound/soc/intel/atom/sst/sst_stream.c`
- Purpose: Stream lifecycle implementation for PCM/compress streams: allocation, start, pause/resume, drain, drop, free, and byte-stream command transport.
- Important symbols: `sst_alloc_stream_mrfld()`, `sst_realloc_stream()`, `sst_start_stream()`, `sst_send_byte_stream_mrfld()`, `sst_pause_stream()`, `sst_resume_stream()`, `sst_drop_stream()`, `sst_drain_stream()`, `sst_free_stream()`.
- Dependencies: Uses stream descriptors from `sst.h`, stream/config ABI from `sst-mfld-dsp.h`, and generic IPC sender `sst_prepare_and_post_msg()`.
- Integration role: Owns the mapping from ALSA/platform stream metadata to firmware stream allocation and control IPC. It is also where mailbox timestamp address (`alloc_param.ts`) is computed.
- Risks: `sst_send_byte_stream_mrfld()` copies from `&bytes->bytes` rather than `bytes->bytes`; same address in practice for a flexible array but stylistically brittle. State machine is manual and spread across `status`, `prev`, `resume_status`, `resume_prev`; wrong sequencing can produce `-EBADRQC`.
- Study notes: Resume handling is worth extra attention: recreated paused streams may be auto-started or left idle depending on `resume_prev`. This file contains most firmware-facing stream state policy.
