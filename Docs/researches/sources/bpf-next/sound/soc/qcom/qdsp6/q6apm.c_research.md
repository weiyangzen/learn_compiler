# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6apm.c

Source group: `group-004378-ba17b8ea4a73`
Grouped report: `Docs/researches/groups/group-004378-ba17b8ea4a73_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6apm.c`
- Purpose: core Audio Process Manager driver built on GPR/AudioReach. It owns graph metadata caches, graph lifecycle commands, shared-memory mapping, and per-graph port callbacks.
- Important symbols/config: global `g_apm`, `q6apm_send_cmd_sync()`, `q6apm_get_audioreach_graph()`, `audioreach_graph_mgmt_cmd()`, `q6apm_graph_open()/close()/prepare()/start()/stop()`, `q6apm_map_memory_fixed_region()`, `q6apm_write_async()`, and `graph_callback()`.
- Dependencies: GPR transport, AudioReach packet allocators and topology parser, ALSA component registration, `idr` caches for graphs/subgraphs/containers/modules.
- Integration role: shared service layer under both `q6apm-dai.c` and `q6apm-lpass-dais.c`. It converts graph IDs into cached AudioReach graph descriptions, allocates graph-local GPR ports, and handles DSP-side buffer-done notifications.
- Risks: `q6apm_get_audioreach_graph()` sends the graph-open packet but ignores the return code; `q6apm_graph_stop()` decrements `start_count` without guarding underflow on mispaired stop calls; `graph_callback()` trusts buffer-token indexing into `rx_data.buf` / `tx_data.buf`; global singleton `g_apm` means only one active APM service instance is modeled.
- Study notes: there are two graph objects: `audioreach_graph` is the shared cached topology, while `q6apm_graph` is a per-open runtime wrapper with callback state, shmem IID, and port handle.
