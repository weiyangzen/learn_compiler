# Research: sources/bpf-next/drivers/hwtracing/intel_th/intel_th.h

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/intel_th/intel_th.h`
- Shared Intel TH public/internal header describing device/driver model, controller capabilities, output descriptors, resource layout, scratchpad semantics, and exported APIs.
- Important symbols: `struct intel_th_output`, `struct intel_th_drvdata`, `struct intel_th_device`, `struct intel_th_driver`, `struct intel_th`; helpers like `intel_th_output_assigned()`, `to_intel_th()`, `to_intel_th_hub()`, `intel_th_device_get_resource()`.
- Dependencies/integration: central contract between `core.c`, PCI glue, and all subdrivers; includes device-type enums, MMIO window indices, output-type enums, and scratchpad bit meanings.
- Risks/study notes: several helpers assume topology invariants (`OUTPUT` child of `SWITCH`); capability bits alter runtime behavior materially (`multi_is_broken`, `host_mode_only`, `has_mintctl`, `tscu_enable`).
