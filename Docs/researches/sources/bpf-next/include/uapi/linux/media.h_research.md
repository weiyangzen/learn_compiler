# Research: sources/bpf-next/include/uapi/linux/media.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/media.h`
- Purpose: core media-controller UAPI: device info, entity/pad/link topology, interface typing, and request API ioctls.
- Important symbols: `media_device_info`, entity function constants `MEDIA_ENT_F_*`, pad/link flags, `media_entity_desc`, `media_pad_desc`, `media_link_desc`, `media_links_enum`, interface type constants, v2 topology structs (`media_v2_*`), and `MEDIA_IOC_*` / request ioctls.
- Dependencies/configuration: depends on ioctl/types; exposes both legacy entity API and newer 4.19+ topology API with version helper macros `MEDIA_V2_*`.
- Integration role: userspace enumerates a media graph, understands node/subdevice relationships, configures links, and allocates media requests for synchronized control/buffer operations.
- Risks: legacy and v2 APIs coexist. Some symbols are kept only to avoid userspace breakage, and comments explicitly warn against using legacy type-range logic for new code. Packed v2 structs are ABI-sensitive.
- Study notes: separate “legacy entity enumeration” from “next-gen topology API.” The request API is a third layer and easy to miss.
