# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_layer.h

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_layer.h`
Purpose: header defining the DE1 plane wrapper `struct sun4i_layer`, extended atomic state `struct sun4i_layer_state`, and cast helpers. Integration role is purely ABI/internal structure sharing between layer, backend, and frontend code.
Risks/study notes: `pipe` exists in state but is not used in the visible implementation; the important extension field here is `uses_frontend`, which explains why custom duplicate/reset/destroy hooks are required.
