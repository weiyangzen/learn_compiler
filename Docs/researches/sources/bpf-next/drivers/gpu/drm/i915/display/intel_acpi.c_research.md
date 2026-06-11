# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_acpi.c

Source group: `group-001646-258903585231`
Grouped report: `Docs/researches/groups/group-001646-258903585231_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_acpi.c`
- Purpose: ACPI/DSM integration for Intel display, including mux-info probing, connector ACPI device IDs, firmware-node assignment, and ACPI video backlight registration.
- Important symbols: DSM GUIDs `intel_dsm_guid` / `intel_dsm_guid2`; probing helpers `intel_dsm_platform_mux_info()`, `intel_dsm_pci_probe()`, `intel_dsm_detect()`; connector metadata paths `intel_acpi_device_id_update()`, `intel_acpi_assign_connector_fwnodes()`; backlight path `intel_acpi_video_register()`.
- Dependencies/config: uses ACPI `_DSM`, PCI VGA enumeration, ACPI child-device lookup, DRM connector iteration, and Intel connector/panel types.
- Integration role: bridges firmware description into the DRM connector model, especially for hybrid graphics mux discovery and stable connector-to-firmware association.
- Risks: much of the DSM parsing is best-effort and debug-oriented; malformed ACPI packages are only logged. `intel_acpi_assign_connector_fwnodes()` depends on final connector ordering and may assign generic child nodes when special internal-panel matching fails.
- Study notes: this is infrastructure glue, not hot-path display logic. The most useful parts are the ACPI device-id mapping and fwnode assignment logic.
