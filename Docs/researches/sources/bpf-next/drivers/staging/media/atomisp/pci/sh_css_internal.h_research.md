# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_internal.h

Source group: `group-003331-63423a627ec2`
Grouped report: `Docs/researches/groups/group-003331-63423a627ec2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_internal.h`
Core host/SP/ISP ABI header: it defines command/event enums that must stay synchronized elsewhere, the DDR address map structs with `static_assert` size checks, SP configuration/pipeline/stage/group layouts, HMM buffer transport structs, queue sizing, and many host-side helper prototypes. This file is the integration center for cross-processor shared memory layout; the dominant risk is silent firmware breakage from any layout/enum change, especially in structs explicitly marked as part of the firmware ABI such as `sh_css_sp_config`, `sh_css_hmm_buffer`, `host_sp_communication`, and `host_sp_queues`.
