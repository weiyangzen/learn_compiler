# Research: sources/bpf-next/sound/soc/amd/vangogh/acp5x.h

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/vangogh/acp5x.h`
- Purpose: shared VanGogh ACP5x ABI header with register-access helpers, stream/device structs, clock-generation bitfield layout, and constant tables.
- Important symbols/config: instance IDs `I2S_SP_INSTANCE`/`I2S_HS_INSTANCE`, period/buffer limits, PTE offsets, `struct i2s_dev_data`, `struct i2s_stream_instance`, `union acp_i2stdm_mstrclkgen`, `acp_get_byte_count()`, `acp5x_set_i2s_clk()`.
- Dependencies/integration: included by all ACP5x legacy driver files; wraps `vg_chip_offset_byte.h`.
- Risks/study notes: `acp5x_set_i2s_clk()` programs a packed bitfield union, so ABI correctness depends on bit ordering matching compiler/kernel expectations for this target. `acp_get_byte_count()` correctly assembles high/low halves through the union.
