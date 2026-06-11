# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_abi16.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_abi16.h`
Header for the ABI16 compatibility layer. It declares ioctl handlers, the notifier/channel/root tracking structs, helper APIs, legacy GEM-domain flags, and DRM ioctl numbers for several ABI16 commands. Integration role is defining the internal and external shape of the compatibility interface; this is ABI-relevant because the ioctl numbers and payload structs are user-facing.
