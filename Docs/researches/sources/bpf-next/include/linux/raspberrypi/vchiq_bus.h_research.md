# Research: sources/bpf-next/include/linux/raspberrypi/vchiq_bus.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/raspberrypi/vchiq_bus.h`
VCHIQ bus/device-model wrapper for child drivers binding onto VCHIQ services. The essential symbols are `vchiq_device`, `vchiq_driver`, the `to_*` helpers, registration APIs, and `module_vchiq_driver()`; integration is standard Linux bus plumbing, with matching/binding behavior defined outside this header.
