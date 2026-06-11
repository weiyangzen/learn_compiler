# Research: sources/bpf-next/arch/x86/lib/copy_user_uncached_64.S

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/copy_user_uncached_64.S`
Implements `copy_to_nontemporal`, copying from user memory into kernel memory with non-temporal stores (`movnti`) and exception handling for both user reads and destination-side machine checks. It handles destination alignment, 64-byte unrolled transfers, 8/4/2/1-byte tails, uses `sfence` before cached tail stores, and returns uncopied bytes in `rax`. Integration role is specialized uncached inbound copy. Study notes: the extable layout is intricate because mid-unroll faults require adjusting remaining length precisely; the function mixes uaccess and MC-sensitive destination semantics.
