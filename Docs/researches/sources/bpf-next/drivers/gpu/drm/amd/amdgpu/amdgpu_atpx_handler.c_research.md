# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_atpx_handler.c

Source group: `group-001320-82d3b3aba3a6`
Grouped report: `Docs/researches/groups/group-001320-82d3b3aba3a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_atpx_handler.c`
- Purpose: ACPI ATPX handler for hybrid graphics laptops, integrating AMDGPU with `vga_switcheroo` for mux/power control between iGPU and dGPU.
- Important symbols/config: global `amdgpu_atpx_priv` caches ACPI handles, supported ATPX functions, D3 bridge PM usability, and quirk bits. `amdgpu_px_quirk_list` currently only carries `AMDGPU_PX_QUIRK_FORCE_ATPX` overrides for specific boards.
- Core flows: `amdgpu_atpx_detect` scans display-class PCI devices, looks for `ATPX` ACPI methods, records whether upstream bridge D3 is usable, and initializes ATPX if exactly two display devices exist. ATPX calls are wrapped by `amdgpu_atpx_call`, then specialized for verify/interface, PX params, power control, display mux, I2C mux, and switch notifications. The exported handler uses those hooks for `switchto`, `power_state`, and client-ID detection.
- Dependencies/integration: depends on ACPI method contracts (`ATPX_*` enums/macros from included headers), PCI enumeration, `vga_switcheroo_register_handler`, and bridge power-management capability.
- Risks: all capability detection depends on firmware correctness; malformed ACPI buffers are size-checked, but behavior still hinges on bit semantics in `valid_flags`/`flags`. Global singleton state means only one ATPX topology is expected. Hybrid-mode logic intentionally disables legacy ATPX power control when bridge PM is usable; wrong detection here can strand the dGPU powered or unpowered.
- Study notes: the switch path orders calls as start notification -> display mux -> I2C mux -> end notification. Discrete power-off adds a fixed 200 ms delay after ATPX power control.
