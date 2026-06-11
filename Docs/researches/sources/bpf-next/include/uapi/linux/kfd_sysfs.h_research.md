# Research: sources/bpf-next/include/uapi/linux/kfd_sysfs.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/kfd_sysfs.h`
Purpose: constant definitions for AMD KFD sysfs/node property interpretation. Important symbols: node capability bits `HSA_CAP_*` / `HSA_CAP2_*`, debug property masks `HSA_DBG_*`, heap types `HSA_MEM_HEAP_TYPE_*`, memory/cache/link flags, and IO-link type enums. Dependencies/integration: pure constant header, meant for userspace parsers of KFD sysfs topology and capability files. Risks/study notes: bitfields pack subfields with mask/shift pairs, so consumers must decode rather than compare raw values casually; semantics complement, but are separate from, `kfd_ioctl.h`.
