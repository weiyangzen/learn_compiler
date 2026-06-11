# Research: sources/bpf-next/arch/openrisc/include/asm/ptrace.h

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/ptrace.h`
- Purpose: kernel-side OpenRISC trap/register frame definition plus helpers for ptrace, syscall restart, stack walking, and return-value access.
- Important symbols: `struct pt_regs` packs `sr/sp/gpr[32]/pc/orig_gpr11`; `STACK_FRAME_OVERHEAD` is the redzone/minimum frame size; `PT_*` constants hardcode assembly-visible offsets.
- Dependencies/integration: includes `spr_defs.h` for `SPR_SR_SM`; offset constants must stay in sync with `entry.S`, `head.S`, `asm-offsets.c`, syscall helpers, and unwinder code.
- Risks/study notes: layout is ABI-critical for exception entry/return; `PT_*` offsets assume 32-bit `long`; comments admit stack-cacheline alignment is imperfect; `regs_get_register()` trusts offsets up to `orig_gpr11` only.
