# Research: sources/bpf-next/sound/soc/tegra/tegra_isomgr_bw.c

Source group: `group-004399-ddbe0050b7f7`
Grouped report: `Docs/researches/groups/group-004399-ddbe0050b7f7_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra_isomgr_bw.c`
- Purpose: Tracks ADMA PCM stream bandwidth and pushes aggregate requirements into Linux interconnect QoS.
- Important symbols: `tegra_isomgr_adma_setbw()` computes KB/s as `channels * (rate / 1000) * sample_bytes`, keeps per-stream/per-device accounting, clamps to `max_bw`, and calls `icc_set_bw()`; `tegra_isomgr_adma_register()` acquires ICC path `"write"`, sizes bookkeeping arrays from ADMAIF SoC data, and initializes mutex/state.
- Dependencies: interconnect framework, PCM runtime metadata, `tegra210_admaif.h` private structs.
- Integration role: Optional bandwidth governor attached to Tegra ADMAIF DAIs; no-op if interconnect path is missing or isomgr was not registered.
- Risks: bandwidth arithmetic truncates `rate / 1000`; stop path subtracts stored bandwidth without extra underflow checks; device-number bounds rely on `soc_data->num_ch`.
- Study notes: `max_bw` is computed pessimistically from `STREAM_TYPE * MAX_SAMPLE_RATE * MAX_BYTES_PER_SAMPLE * max_stream_ch * max_pcm_device`.
