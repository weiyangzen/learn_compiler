# Research: sources/bpf-next/include/linux/raspberrypi/vchiq.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/raspberrypi/vchiq.h`
Public kernel-facing VCHIQ API for opening services, handling messages, and doing bulk transfers to VideoCore. Important symbols are the FOURCC macro, reason/bulk/option enums, `vchiq_header`, service callback signature, service parameter structs, and the lifecycle/message/bulk function set; risks are callback ABI complexity, service-handle lifetime management, and version compatibility being enforced elsewhere.
