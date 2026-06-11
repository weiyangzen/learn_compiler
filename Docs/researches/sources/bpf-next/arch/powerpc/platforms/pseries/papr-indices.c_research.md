# Research: sources/bpf-next/arch/powerpc/platforms/pseries/papr-indices.c

Source group: `group-000850-6586aa10b45d`
Grouped report: `Docs/researches/groups/group-000850-6586aa10b45d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr-indices.c`
- Purpose: userspace interface for RTAS `ibm,get-indices`, `ibm,set-dynamic-indicator`, and `ibm,get-dynamic-sensor-state`.
- Important symbols/config: `rtas_ibm_get_indices()`, sequence helpers `indices_sequence_begin/end`, `papr_indices_create_handle()`, `papr_dynamic_indicator_ioc_set()`, `papr_dynamic_sensor_ioc_get()`, miscdevice `/dev/papr-indices`.
- Dependencies: RTAS work-area API, shared sequence/blob helpers in `papr-rtas-common.*`, UAPI `papr-indices.h`, global RTAS function locks (`rtas_ibm_get_indices_lock`, etc.).
- Integration role: snapshots sequence-based RTAS output into immutable blobs exposed through anonymous FDs, while also providing immediate ioctl-style dynamic sensor/indicator operations.
- Risks: `ibm,get-indices` sequences must not interleave, so correctness relies on the shared mutex and eager prefetch into a blob; dynamic indicator/sensor requests depend on location-code strings being NUL-terminated and within `LOC_CODE_SIZE`.
- Study notes: the read side returns fixed `RTAS_GET_INDICES_BUF_SIZE` chunks because the RTAS call does not report exact bytes written; `RTAS_SEQ_START_OVER` is translated to `-EAGAIN` so the common layer retries the whole sequence.
