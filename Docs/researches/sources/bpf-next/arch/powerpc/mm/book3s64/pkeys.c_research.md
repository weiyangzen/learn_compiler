# Research: sources/bpf-next/arch/powerpc/mm/book3s64/pkeys.c

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s64/pkeys.c`
Implements powerpc memory protection keys, plus Book3S KUEP/KUAP enablement for the pkey-backed path. It discovers key count from device tree or CPU heuristics, builds `default_amr/default_iamr/default_uamor`, reserves architecturally or kernel-owned keys, exposes per-mm initialization and pkey access mutation (`__arch_set_user_pkey_access()`), and overrides execute-only `mprotect()` handling via a reserved `execute_only_key`. Integration is with AMR/IAMR/UAMOR registers, VMA/PTE pkey encoding, and boot-time KUEP/KUAP feature enablement; major risk is feature matrix sensitivity, especially 4K-page kernels that can only represent 8 keys and hash mode where lack of pkeys disables KUEP/KUAP.
