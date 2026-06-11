# Research: sources/bpf-next/include/uapi/asm-generic/resource.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/asm-generic/resource.h`
- Purpose: generic resource-limit identifiers and `RLIM_INFINITY`.
- Important symbols/config: defines `RLIMIT_*` values through `RLIMIT_RTTIME` and `RLIM_NLIMITS`; several mid-range constants are overrideable for arch compatibility.
- Dependencies/integration: used by `getrlimit/setrlimit/prlimit` UAPI.
- Risks/study notes: numbering stability matters; comments note historical arch-order differences.
