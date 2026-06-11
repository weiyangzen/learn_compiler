# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/opal-prd.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/opal-prd.h`
Purpose: UAPI for the OPAL PRD diagnostics misc device, including version query and SCOM read/write ioctls. Dependencies/integration: PowerNV firmware/userspace diagnostics bridge; risk/study note: kernel-interface versioning is explicit, while actual PRD message contents are intentionally left private.
