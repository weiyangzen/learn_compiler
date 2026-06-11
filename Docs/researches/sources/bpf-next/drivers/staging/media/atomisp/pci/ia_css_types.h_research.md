# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_types.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_types.h`
Central public type hub and one of the most integration-heavy headers. It pulls in all kernel-specific config/table types, defines common primitives (`ia_css_ptr`, resolution/coordinate/vector/data descriptors), shading/grid/morph/DVS/capture config structures, and the large pointer-based `struct ia_css_isp_config` used throughout pipe/stream APIs. Important notes are in comments: many config pointers are deep-copied on set/get, but shading/morph pointers are not; shading info encodes hardware-specific geometry in Bayer-quad units. Risks are high: this is effectively the host/API ABI, spans multiple ISP generations, and mixes opaque ownership with generation-specific fields.
