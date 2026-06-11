# Research: sources/bpf-next/include/uapi/linux/pfrut.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/pfrut.h`
Purpose: ioctl ABI for platform firmware runtime update and associated telemetry/log retrieval. Core symbols are `PFRU_IOC_*`/`PFRT_LOG_IOC_*`, status enum `pfru_dsm_status`, and several fixed-layout structs for capsule headers, capability queries, communication buffers, update results, and log metadata/data info. Risks/study: the API exposes physical-address style fields and GUID-like raw byte arrays, so consumers need strict structure parsing and should treat status/ext_status as firmware-defined rather than self-describing.
