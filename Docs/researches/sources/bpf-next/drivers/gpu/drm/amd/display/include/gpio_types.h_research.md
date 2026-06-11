# Research: sources/bpf-next/drivers/gpu/drm/amd/display/include/gpio_types.h

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/gpio_types.h`
Purpose: shared GPIO enums and configuration structures.

Important symbols/configuration: result codes, GPIO categories (`gpio_id`), pin descriptors (`gpio_pin_info`), mode enum (`gpio_mode`), DDC/HPD/generic/GSL enums, config union (`struct gpio_config_data`), and specialized config payloads for DDC, HPD, generic mux, and GSL mux.

Dependencies/integration: base type vocabulary for both `gpio_interface.h` and `gpio_service_interface.h`; avoids heavier inter-component includes by storing some identifiers as plain integers (`gsl_group` comment).

Risks: some enum bounds look asymmetric or intentionally narrow (`GPIO_GENERIC_MAX = GPIO_GENERIC_B` despite A..G existing), so callers should not assume MIN/MAX cover all listed enum constants. Bitmask constants (`BUNDLE_A_MASK`, `BUNDLE_B_MASK`) are unexplained here.

Study notes: this file defines the control plane for GPIO objects; actual behavior depends on implementation elsewhere.
