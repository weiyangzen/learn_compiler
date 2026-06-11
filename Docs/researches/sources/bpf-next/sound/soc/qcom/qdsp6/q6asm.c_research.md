# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6asm.c

Source group: `group-004378-ba17b8ea4a73`
Grouped report: `Docs/researches/groups/group-004378-ba17b8ea4a73_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6asm.c`
- Purpose: legacy ASM APR service driver. It allocates per-session `audio_client` objects, maps memory, sends stream/session control commands, configures codec/media blocks, and demultiplexes APR callbacks.
- Important symbols/config: `struct q6asm`, `struct audio_client`, `q6asm_audio_client_alloc()`, `q6asm_map_memory_regions()`, `q6asm_open_write()`, `q6asm_open_read()`, `q6asm_media_format_block_multi_ch_pcm()`, `q6asm_write_async()`, `q6asm_read()`, and the service callback pair `q6asm_stream_callback()` / `q6asm_srvc_callback()`.
- Dependencies: APR transport, `q6core_get_svc_api_info()` indirectly in probe setup, channel mapping helper `q6dsp_map_channels()`, and ALSA codec/profile enums from UAPI.
- Integration role: lower transport/runtime layer used by `q6asm-dai.c`. It turns FE stream operations into actual ASM packet sequences and maintains DSP-visible buffer bookkeeping per playback/capture port.
- Risks: session table is global inside one service instance and 1-based, so misuse of session IDs is easy; `q6asm_map_memory_regions()` silently returns success if buffers are already allocated, which can mask stale-state bugs; `q6asm_stream_callback()` interprets write-done payload via `result->opcode/status` address checks, so payload ABI changes would break it badly; memory-map wait logic is shared through `q6asm->mem_wait`, increasing coupling between clients.
- Study notes: control commands split into two synchronization paths: `q6asm_ac_send_cmd_sync()` waits on `ac->cmd_wait` for stream/session control, while shared-memory map/unmap waits on the service-level `mem_wait`.
