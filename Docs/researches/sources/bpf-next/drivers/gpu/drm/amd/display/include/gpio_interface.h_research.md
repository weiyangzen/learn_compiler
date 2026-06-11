# Research: sources/bpf-next/drivers/gpu/drm/amd/display/include/gpio_interface.h

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/gpio_interface.h`
Purpose: opaque GPIO handle API for open/read/write/mode/config/lock operations.

Important symbols/configuration: `struct gpio` is opaque; lifecycle is `dal_gpio_open*`/`dal_gpio_close`; accessors expose mode, ID, enum value, pin info, sync source, output polarity, and typed downcasts (`dal_gpio_get_ddc/hpd/generic`).

Dependencies/integration: depends on `gpio_types.h` enums/config structs and `grph_object_defs.h` for `sync_source`. This is the per-pin interface used by higher-level GPIO/DDC/HPD services.

Risks: interface is stateful but contract details are external; `open` vs `open_ex` difference is not documented here; error reporting is coarse (`enum gpio_result`).

Study notes: use this header with `gpio_service_interface.h`; this file is the consumer-facing per-object API, not the factory/service layer.
