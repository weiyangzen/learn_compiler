# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/virtual/virtual_stream_encoder.h

Source group: `group-001397-4dcb9f1f6a76`
Grouped report: `Docs/researches/groups/group-001397-4dcb9f1f6a76_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/virtual/virtual_stream_encoder.h`
- Purpose/integration: constructor and factory declarations for the virtual stream encoder.
- Key symbols/deps: depends on `stream_encoder.h`; exposes both `construct` and heap-allocating `create`.
- Risks/study notes: minimal surface, but callers must know whether they own allocation or want the convenience creator.
