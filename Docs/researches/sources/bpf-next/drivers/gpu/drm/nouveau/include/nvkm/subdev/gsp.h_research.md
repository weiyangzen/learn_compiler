# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/gsp.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/gsp.h`
Very large GSP subdevice interface. `struct nvkm_gsp` aggregates Falcon firmware objects, WPR/heap/radix/SG memory regions, shared-memory command/message queues, internal RM clients/objects, interrupt mappings, BAR/GR metadata, registry RPC state, and debugfs logs; many inline helpers wrap RPC, control, alloc/free, and event creation. Integration role is the embedded RM/GSP control plane for modern GPUs. Risks are extremely high: this header defines message-routing, object-lifetime, and firmware-memory layouts that act like internal ABI contracts.
