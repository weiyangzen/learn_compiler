# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/compressor.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/compressor.h`
- Models frame-buffer compression/FBC support through `struct compressor` and `compressor_funcs`.
- Important pieces are FBC capability/config enums (`fbc_compress_ratio`, max-resolution enums), `union fbc_physical_address`, `struct compr_addr_and_pitch_params`, and compressor state fields such as `attached_inst`, `options.bits`, surface address, panel dimensions, memory layout, and compression ratio requirements.
- Integration/risk notes: interfaces with BIOS/parser-facing types and likely panel/power paths; the struct carries persistent HW capability and allocation metadata. Risks are packed bitfield assumptions, address-width handling via union aliasing, and stale capability limits if newer hardware exceeds the hardcoded maximum-resolution constants.
