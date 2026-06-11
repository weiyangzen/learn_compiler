# Research: sources/bpf-next/arch/powerpc/include/asm/uaccess.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/uaccess.h`
Purpose: architecture implementation of scalar user access, bulk copy, clear-user, masked/speculation-safe user access, and machine-check-safe copy-to-user variants. Important symbols: `get_user`/`put_user`, `raw_copy_*_user`, KUAP-aware `user_access_begin/end`, multiple masking strategies, and fixup-table inline asm. Dependencies/integration: ties together exception tables, KUAP, speculative execution barriers, VMX copy paths, page/task size layout, and compiler support (`CONFIG_CC_HAS_ASM_GOTO_OUTPUT`); risk/study note: this is security-critical and extremely configuration-sensitive, especially around prefixed instruction forms, masking strategy selection, and fallback/error paths.
