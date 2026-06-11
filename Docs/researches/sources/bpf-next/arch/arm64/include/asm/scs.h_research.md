# Research: sources/bpf-next/arch/arm64/include/asm/scs.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/scs.h`
Purpose: shadow call stack support in both assembly and C. Assembly macros manage `x18` save/restore/current-load; C side provides dynamic enablement for patched PAC->SCS unwinding and exposes `__pi_scs_patch()`. Risk: behavior is highly config-dependent (`CONFIG_SHADOW_CALL_STACK`, `CONFIG_UNWIND_PATCH_PAC_INTO_SCS`) and tied to unwind metadata rewriting.
