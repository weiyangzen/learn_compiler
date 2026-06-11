# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/virtual/virtual_link_encoder.h

Source group: `group-001397-4dcb9f1f6a76`
Grouped report: `Docs/researches/groups/group-001397-4dcb9f1f6a76_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/virtual/virtual_link_encoder.h`
- Purpose/integration: single constructor declaration for the virtual link encoder.
- Key symbols/deps: depends only on `link_encoder.h`; exposes `virtual_link_encoder_construct()` for callers that manage allocation themselves.
- Risks/study notes: trivial header, but it marks the virtual encoder as a first-class backend alongside hardware encoders.
