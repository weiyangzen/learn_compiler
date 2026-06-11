# Research: sources/bpf-next/include/net/tc_act/tc_csum.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_act/tc_csum.h`
Purpose: tc action metadata for checksum-fixup operations. Important symbols: `struct tcf_csum_params`, `update_flags`, `action`, `struct tcf_csum`, and accessor `tcf_csum_update_flags()`. Dependencies/integration: depends on tc action API plus UAPI `linux/tc_act/tc_csum.h`, and exposes flags via RCU-safe reads. Risks/study notes: callers must tolerate concurrent parameter replacement; research should pair these flags with the UAPI definitions to see which protocol checksums can be updated.
