# Research: sources/bpf-next/include/media/ipu-bridge.h

Source group: `group-003827-f3ba2419a048`
Grouped report: `Docs/researches/groups/group-003827-f3ba2419a048_research.md`

## `sources/bpf-next/include/media/ipu-bridge.h`
Purpose: ACPI/software-node bridge API for Intel IPU camera sensor discovery and instantiation. It defines software-node construction macros, SSDB buffer layout, property/name helper structs, sensor/runtime state (`ipu_sensor`, `ipu_bridge`), and feature-gated helper APIs such as `ipu_bridge_init()`.  
Dependencies/integration: deeply tied to ACPI IDs, software nodes, V4L2 fwnode orientation, and optional IVSC/VCM topology. Risk/study note: this header encodes binary layout (`__packed` SSDB) and generated property-name buffers, so structure fidelity and string sizing are critical.
