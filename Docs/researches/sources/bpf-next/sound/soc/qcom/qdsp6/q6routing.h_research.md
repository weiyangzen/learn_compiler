# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6routing.h

Source group: `group-004379-9189ecc6a014`
Grouped report: `Docs/researches/groups/group-004379-9189ecc6a014_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6routing.h`
- Purpose: narrow public header for the routing component’s stream lifecycle hooks.
- Exports: `q6routing_stream_open()` and `q6routing_stream_close()`.
- Integration role: lets frontend/ASM code ask the routing component to materialize or tear down ADM COPP routing.
- Dependencies: no type exposure beyond integers, keeping callers decoupled from routing internals.
- Risks / notes: interface is minimal and hides routing state; `stream_type` is part of ABI even though visible implementation does not use it.
