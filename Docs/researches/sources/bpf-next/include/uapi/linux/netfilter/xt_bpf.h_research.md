# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_bpf.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_bpf.h`
Purpose: match payload for classic/eBPF-backed packet filters. Important symbols: instruction/path limits, `xt_bpf_info`, `xt_bpf_modes`, `xt_bpf_info_v1` with fd/path/bytecode union and kernel program pointer. Integration role: embeds cBPF or references pinned/ELF-loaded programs from xt rules; risks/study notes: fixed max instruction count and revisioned union require careful size selection.
