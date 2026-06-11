# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_atpx_handler.c

Source group: `group-001787-84cabc946fc7`
Grouped report: `Docs/researches/groups/group-001787-84cabc946fc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_atpx_handler.c`
- Purpose: ACPI ATPX handler for muxed/hybrid laptop graphics; discovers ATPX, validates capabilities, powers the dGPU, switches display/I2C muxes, and registers a `vga_switcheroo` handler.
- Important symbols/config: `struct radeon_atpx_functions`, `struct radeon_atpx`, singleton `radeon_atpx_priv`, ACPI payload structs (`atpx_verify_interface`, `atpx_px_params`, `atpx_power_control`, `atpx_mux`), and control flow through `radeon_atpx_call()`, `radeon_atpx_validate()`, `radeon_atpx_switchto()`, `radeon_atpx_power_state()`, `radeon_register_atpx_handler()`.
- Dependencies/integration: depends on ACPI object evaluation, PCI display-device enumeration, upstream bridge `bridge_d3` capability, and `vga_switcheroo`; hybrid detection changes whether legacy ATPX power control is used.
- Risks/study notes: logic is global/singleton and assumes one ATPX topology; BIOS capability bits are not fully trustworthy, so `validate()` patches behavior based on PX flags. The code treats IGD power control as unsupported and uses hardcoded delays for dGPU power-off, which are likely firmware-contract requirements.
