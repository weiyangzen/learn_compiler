# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_bios_types.h

Source group: `group-001387-0a0babbd6141`
Grouped report: `Docs/researches/groups/group-001387-0a0babbd6141_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_bios_types.h`
Purpose: interface layer for VBIOS access, allowing DC either to use its internal BIOS parser or a caller-supplied implementation.

Important symbols/configuration:
- `struct dc_vbios_funcs`: large vtable for BIOS queries and commands.
  - Query side: connector enumeration, source-object routing, I2C/HPD info, panel info, GPIO pins, encoder caps, board layout, SoC bounding-box info, connector speed/LTTPR caps.
  - Command side: CRTC source selection, encoder/transmitter control, clock programming, spread spectrum, timing programming, display engine PLL, power gating, panel control.
- `struct dc_bios`: concrete BIOS object carrying the function table, BIOS image pointers/sizes, context, MMIO scratch register map, integrated info, firmware/VRAM/golden-table caches.

Dependencies:
- `include/bios_parser_types.h` supplies `dc_bios`, `graphics_object_id`, `bp_*` types, `integrated_info`, and result enums.

Integration role:
- Serves as the BIOS abstraction boundary for link/clock/panel bring-up and board-specific capability discovery.
- `dc_init_data` in `dc.h` exposes `vbios_override`, so the rest of DC is designed to consume this interface generically.

Risks:
- The interface mixes immutable discovery and mutable hardware commands in one vtable; callers need correct lifetime and power-state assumptions.
- `bios_local_image`, cached `fw_info`, `vram_info`, `bb_info`, and `golden_table` imply internal cache coherency obligations not enforced by the type system.

Study notes:
- This is an internal ABI surface: the exact shape of `dc_vbios_funcs` matters if alternate BIOS implementations are plugged in.
- The command set shows which low-level operations DC still expects BIOS assistance for.
