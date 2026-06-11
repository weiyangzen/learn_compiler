# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_acpi.h

Source group: `group-001786-7bb0e7b8049b`
Grouped report: `Docs/researches/groups/group-001786-7bb0e7b8049b_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_acpi.h`
Purpose: header-only ABI map for Radeon ACPI interactions. It documents and names the firmware control methods the driver uses: `ATIF` for BIOS/notification exchange, `ATPX` for hybrid graphics and dGPU power/mux control, `ATRM` for VBIOS ROM reads on PowerXpress, and `ATCS` for chipset-specific PCIe/dock functionality.

Important symbols/configuration: the file is mostly numeric protocol constants such as `ATIF_FUNCTION_*`, `ATPX_FUNCTION_*`, `ATCS_FUNCTION_*`, plus bitmasks for supported notifications/functions, pending BIOS requests, display vectors, power-source values, PCIe request types, and return codes. The only callable API here is a small `CONFIG_VGA_SWITCHEROO`-guarded ATPX helper surface: `radeon_register_atpx_handler()`, `radeon_has_atpx()`, `radeon_is_atpx_hybrid()`, and related power-display queries.

Dependencies: only forward declarations for `struct radeon_device` and `struct acpi_bus_event`; real behavior lives elsewhere. The compile-time dependency on `CONFIG_VGA_SWITCHEROO` makes ATPX integration optional.

Integration role: shared contract between ACPI-handling code and the rest of the Radeon driver. The comments are effectively part of the binary interface because they define argument and output buffer layouts byte-for-byte.

Risks: there are no C structs for the ACPI payloads, so callers must manually marshal fixed-size buffers exactly as documented. Any mismatch in field order, width, or bit interpretation will silently break firmware interaction. Because this is just constants, correctness depends entirely on consumers respecting the documented layouts.

Study notes: treat the long comments as the primary spec. The naming is consistent: `*_SUPPORTED` describes capability bits, `ATIF_*_REQUEST` describes pending BIOS requests, and display/power enums are shared vocabulary for downstream ACPI code.
