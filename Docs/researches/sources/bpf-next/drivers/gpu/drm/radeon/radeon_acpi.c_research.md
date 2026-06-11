# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_acpi.c

Source group: `group-001785-c5883f3f13ed`
Grouped report: `Docs/researches/groups/group-001785-c5883f3f13ed_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_acpi.c`
- Purpose: ACPI integration for Radeon, specifically AMD ATIF and ATCS firmware interfaces plus ACPI event handling for brightness, display-related dGPU wakeups, AC/DC power events, and PCIe performance negotiation.
- Important symbols/configuration: packed ACPI payload structs (`atif_verify_interface`, `atif_system_params`, `atif_sbios_requests`, `atcs_verify_interface`, `atcs_pref_req_input`, `atcs_pref_req_output`); helper calls `radeon_atif_call()` and `radeon_atcs_call()`; capability parsers and verifiers; exported helpers `radeon_acpi_is_pcie_performance_request_supported()`, `radeon_acpi_pcie_notify_device_ready()`, `radeon_acpi_pcie_performance_request()`, `radeon_acpi_init()`, and `radeon_acpi_fini()`.
- Dependencies: ACPI core, PCI/PM runtime/power-supply/backlight subsystems, DRM probe helpers, and Radeon-local PM/ATOM/ACPI headers. It conditionally uses VGA switcheroo/ATPX support for muxed-power display cases.
- Integration role: bridges firmware policy and driver behavior. `radeon_acpi_init()` discovers supported ATIF/ATCS functions and registers an ACPI notifier; `radeon_acpi_event()` routes AC adapter changes into PM handling and forwards ACPI video notifications into `radeon_atif_handler()`; the ATCS helpers expose firmware-mediated PCIe speed changes to the rest of the driver.
- Risks: firmware buffer parsing is size-checked but still trusts ACPI-provided layout and semantics; only a subset of SBIOS requests is acted on, with explicit `TODO` for others; the PCIe performance request path retries `ATCS_REQUEST_IN_PROGRESS` only three times and then falls through to success (`return 0`) even if completion was never observed, which looks like a correctness hazard.
- Study notes: follow the call chain `radeon_acpi_init()` -> interface verification -> notifier registration, then `radeon_acpi_event()` -> `radeon_atif_handler()`. The most consequential behaviors here are backlight hotkey propagation, PX dGPU display wake handling with runtime PM, and ATCS-mediated PCIe link-speed requests.
