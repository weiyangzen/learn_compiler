# Research: sources/bpf-next/drivers/gpu/drm/ast/ast_drv.h

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/ast/ast_drv.h`
- Purpose: central private header defining AST device structures, enums, register-access helpers, quirk flags, output topology, and public intra-driver prototypes.
- Important symbols: `enum ast_chip`, `enum ast_tx_chip`, `struct ast_device`, `struct ast_device_quirks`, `struct ast_plane`, `struct ast_cursor_plane`, `struct ast_crtc_state`, register accessors like `ast_get_index_reg_mask()`, and ASTDP/DP501 constants.
- Dependencies/integration: nearly every AST source depends on this header; it is the internal ABI between generation-specific POST code, mode setting, cursor, and output blocks.
- Risks/study notes: many inline helpers directly manipulate MMIO and indexed VGA ports, so callers must already have established the right access mode and locking discipline. The union of output substructures implies only one active output flavor per device.
