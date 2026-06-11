# Research: sources/bpf-next/include/uapi/drm/asahi_drm.h

Source group: `group-003861-d2fcad428693`
Grouped report: `Docs/researches/groups/group-003861-d2fcad428693_research.md`

## `sources/bpf-next/include/uapi/drm/asahi_drm.h`
Purpose: modern, extensible DRM UAPI for Apple GPU support in Asahi Linux: params, VMs, GEMs, queueing, binding, and command submission.

- Important symbols/config: ioctl id enum `drm_asahi_ioctl_id`; `drm_asahi_params_global` and `drm_asahi_feature`; VM create/destroy structs; GEM create/mmap/bind-object structs with flags; bind op structs and `drm_asahi_vm_bind`; queue create/destroy with priorities; sync item structs; flat command-buffer model using `drm_asahi_cmd_header`; synthetic attachment commands; render/compute payload structs (`drm_asahi_cmd_render`, `drm_asahi_cmd_compute`); timestamp/helper/ZLS/background program helper structs; `DRM_IOCTL_ASAHI_*` enum constants.
- Dependencies: `drm.h`; DRM IOCTL macros and integer typedefs.
- Integration role: full userspace/kernel boundary for Mesa/driver stack on Apple GPUs, including VM-managed address spaces and firmware-oriented render/compute submission.
- Risks: strong zero-padding/MBZ discipline is part of extensibility contract. Command buffer is a packed protocol without unions in extensible structs by design. Many fields are literal hardware register values; correctness depends on userspace assembling them consistently.
- Study notes: the header itself documents its ABI philosophy well. Key concepts are VM-private BOs, flat submit buffers, explicit queue priorities, and synthetic attachment commands for firmware hints.
