# Research: sources/bpf-next/drivers/gpu/drm/ast/ast_ddc.c

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/ast/ast_ddc.c`
- Purpose: bit-banged DDC/I2C adapter for monitor probing over AST indexed VGA registers.
- Important symbols: `struct ast_ddc`, `ast_ddc_algo_bit_data_{setsda,setscl,getsda,getscl}`, transfer lock hooks, and `ast_ddc_create()`.
- Dependencies/integration: uses `i2c-algo-bit`, DRM-managed allocation, and the driver-wide `modeset_lock` to serialize register access against modesets.
- Risks: low-level GPIO polling loops use large fixed iteration counts and may spin for a while on broken hardware. The line-sampling logic waits for stable repeated reads, which helps debounce but can mask edge timing issues.
- Study notes: the adapter is fully software-driven; no hardware I2C engine is exposed in visible code.
