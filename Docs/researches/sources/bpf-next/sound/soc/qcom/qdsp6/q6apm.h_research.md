# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6apm.h

Source group: `group-004378-ba17b8ea4a73`
Grouped report: `Docs/researches/groups/group-004378-ba17b8ea4a73_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6apm.h`
- Purpose: public header for the APM/AudioReach runtime.
- Important symbols/config: callback/event constants (`APM_CLIENT_EVENT_*`), token packing masks, `struct q6apm`, `struct q6apm_graph`, `struct audioreach_graph_data`, and exported graph/memory/media-format helpers.
- Dependencies: GPR/APR types, ALSA types, `audioreach.h`, and shared LPASS port enums from `../common.h`.
- Integration role: contract used by FE/BE DAI drivers and any helper code that needs to open graphs, map DMA buffers, or submit shared-memory read/write packets.
- Risks: duplicates channel constants already present in `q6dsp-common.h`; exposes some internal runtime structure fields, which makes later refactoring harder.
- Study notes: the API boundary is intentionally small: open/close graph, configure media format, map memory, submit I/O, and query hw pointer.
