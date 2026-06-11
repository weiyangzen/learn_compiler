# Research: sources/bpf-next/include/uapi/linux/mempolicy.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/mempolicy.h`
- Purpose: UAPI constants for NUMA memory policy syscalls (`set_mempolicy`, `mbind`, `get_mempolicy`) and related reclaim controls.
- Important symbols/deps: Policy modes (`MPOL_*`), mode flags (`MPOL_F_*`), mbind flags (`MPOL_MF_*`), internal policy bits, and zone reclaim sysctl bits are all defined here.
- Integration/risk/study notes: Several namespaces of flags coexist and are intentionally passed in the same integer space, so mixing mode and operation flags incorrectly is an interface hazard; `MPOL_MF_LAZY` is explicitly unsupported; study which flags are userspace-settable versus internal-only.
