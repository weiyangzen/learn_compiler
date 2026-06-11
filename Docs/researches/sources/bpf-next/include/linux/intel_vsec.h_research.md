# Research: sources/bpf-next/include/linux/intel_vsec.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/intel_vsec.h`
Purpose: core shared definitions for Intel VSEC/DVSEC-based auxiliary device discovery, especially PMT-related features.  
Important symbols: VSEC capability bits and IDs, `struct intel_vsec_header`, quirk flags, PMT callback/dependency structures, `intel_vsec_platform_info`, `intel_vsec_device`, telemetry region/group structs, aux-device helpers, registration APIs, and optional PMT region lookup.  
Dependencies/integration: central glue between PCI/ACPI discovery tables, auxiliary bus devices, TPMI/PMT clients, and platform mapping data.  
Risks/study notes: the header encodes multiple discovery sources and quirk paths; feature dependencies and capability bits make probe ordering and supplier availability part of the contract.
