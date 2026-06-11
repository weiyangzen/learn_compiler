# Research: sources/bcc/libbpf-tools/compat.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/compat.h`
- Purpose/role: public declarations for the compat buffer wrapper plus a local `libbpf_reallocarray` fallback.
- Key points: defines callback types, `POLL_TIMEOUT_MS`, buffer API prototypes, and overflow-safe array reallocation. Study note: this header is the shared contract for tools like `filelife` that want ringbuf when possible but perf-buffer fallback on older kernels.
