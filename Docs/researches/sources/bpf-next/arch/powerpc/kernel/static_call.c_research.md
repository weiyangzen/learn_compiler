# Research: sources/bpf-next/arch/powerpc/kernel/static_call.c

Source group: `group-000825-aba98c442e03`
Grouped report: `Docs/researches/groups/group-000825-aba98c442e03_research.md`

## `sources/bpf-next/arch/powerpc/kernel/static_call.c`
- Purpose: runtime patching backend for PowerPC `static_call`.
- Important symbols/config: `arch_static_call_transform()`, `PPC_SCT_RET0`, `PPC_SCT_DATA`, `__static_call_return0`, `patch_instruction()`, `patch_branch()`, `patch_ulong()`, `text_mutex`.
- Dependencies: PowerPC text patching primitives from `asm/text-patching.h`, branch-range checks (`is_offset_in_branch_range()`), and the generic static call tramp/site contract.
- Integration role: converts static-call sites/trampolines between nop/branch/blr/li-0 forms depending on whether the target is absent, `return0`, directly reachable, or requires an out-of-line trampoline.
- Risks: wrong branch reachability or patch sequence would corrupt executable text; failures are treated as fatal via `panic()`, reflecting how fundamental this mechanism is.
- Study notes: there are three transform cases: call site only, trampoline only, or both. Tail calls patch to plain branches/`blr`; non-tail calls patch linked branches or `li r3,0` for `return0`.
