# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6asm.h

Source group: `group-004378-ba17b8ea4a73`
Grouped report: `Docs/researches/groups/group-004378-ba17b8ea4a73_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6asm.h`
- Purpose: public API/header for the ASM runtime.
- Important symbols/config: command/event constants (`CMD_*`, `ASM_CLIENT_EVENT_*`), stream mode enum (`LEGACY_PCM_MODE`, etc.), token masks, codec config structs (`q6asm_flac_cfg`, `q6asm_wma_cfg`, `q6asm_alac_cfg`, `q6asm_ape_cfg`), and exported session/buffer helpers.
- Dependencies: `q6dsp-common.h` for PCM channel constants and shared types.
- Integration role: interface consumed by `q6asm-dai.c` and possibly machine drivers that need direct session control.
- Risks: some exported APIs are tightly coupled to internal packet semantics, so callers must already understand ASM stream/session distinctions; header exposes only opaque `struct audio_client`, which is good for isolation but means lifetimes are entirely API-driven.
- Study notes: the header mirrors the layering in `q6asm.c`: allocate client, open stream, set media format, map memory, run/pause/eos, then free.
