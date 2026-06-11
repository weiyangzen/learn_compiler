# Research: sources/bpf-next/include/linux/agpgart.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/agpgart.h`
- Purpose: front-end/userspace-facing AGPGART data structures layered atop the backend API.
- Important symbols/configuration: ioctl-style payload structs (`agp_info`, `agp_setup`, `agp_region`, `agp_allocate`, `agp_bind`, `agp_unbind`), per-client/controller tracking structs, and `struct agp_front_data` holding mutex, controller lists, and access flags.
- Dependencies/integration: includes `linux/agp_backend.h`, UAPI `linux/agpgart.h`, and kernel mutex support.
- Risks: several structures mirror userspace ABI concepts directly; linked-list-style ownership again suggests legacy lifetime rules and shared mutable global state.
- Study notes: this header is the bookkeeping side of AGP resource management, while actual bridge behavior lives in the backend header and implementation.
