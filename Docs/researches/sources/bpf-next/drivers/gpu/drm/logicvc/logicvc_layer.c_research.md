# Research: sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_layer.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_layer.c`
Purpose: plane/layer implementation for LogiCVC, covering supported format tables, per-layer DT parsing, plane atomic check/update/disable, optional buffer-offset decomposition for non-address-capable IP, alpha programming, z-order, and layer discovery/registration. Important symbols are `logicvc_layer_buffer_find_setup`, `logicvc_layer_formats_lookup`, `logicvc_layer_init`, and the plane helper callbacks. Risks/study notes: buffer setup arithmetic truncates physical-address deltas to `u32`, and the path for non-`layer_address` hardware is strict about reserved-memory layout; study the layer-address-capable vs offset-based split because it drives most conditionals in this file.
