# Research: sources/bpf-next/drivers/gpu/drm/amd/include/amd_pcie_helpers.h

Source group: `group-001452-c9f29e5cf6e7`
Grouped report: `Docs/researches/groups/group-001452-c9f29e5cf6e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/amd_pcie_helpers.h`
Purpose: inline helpers that interpret the PCIe capability masks from `amd_pcie.h` and choose workable generation/lane settings.

Important symbols/configuration: `is_pcie_gen3_supported()` and `is_pcie_gen2_supported()` are simple mask checks. `get_pcie_gen_support()` combines ASIC capability bits and system capability bits to resolve a requested `ns_pcie_gen` to `PP_PCIEGen1/2/3`. `get_pcie_lane_support()` resolves a requested lane count against width capability bits, preferring the requested width, then smaller widths, then larger widths.

Dependencies: `amd_pcie.h`, external `PP_PCIEGen*` constants, `pr_err`, `bool`, and fixed-width integer types.

Integration role: policy glue between raw capability bitfields and the power-management state machine that asks for a target PCIe generation or width.

Risks: `get_pcie_gen_support()` only understands Gen1/2/3 in visible code, even though `amd_pcie.h` defines Gen4/Gen5 bits. `get_pcie_lane_support()` uses literal bit shifting (`0x10000 << i`) rather than named macros, so it is tightly coupled to mask layout. The `if (j > 7)` error check appears unreachable for the loop as written; failure to find a width may silently return the original request.

Study notes: the helper logic treats ASIC-only single-value cases specially, otherwise it falls back to system capability bits and the requested state.
