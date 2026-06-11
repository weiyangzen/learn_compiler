# Research: sources/bpf-next/drivers/gpu/host1x/bus.h

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/bus.h`
Declares the host1x bus interface exposed to the rest of the driver stack: `host1x_bus_type`, `host1x_register()`, and `host1x_unregister()`. It depends only on forward declarations, so the integration point is bus registration from `dev.c`; study note: the real behavior lives elsewhere, so this header is purely ABI glue for host1x child-device enumeration.
