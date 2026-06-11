# Research: sources/bpf-next/arch/loongarch/kernel/signal.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kernel/signal.c`
- Implements LoongArch signal delivery/return: builds `rt_sigframe`, saves/restores GPR state plus optional FP/LSX/LASX/LBT extended contexts, and handles syscall restart semantics in `arch_do_signal_or_restart()`.
- Key structures are `extctx_layout` and `_ctx_layout`, which describe stacked optional context blocks tagged by `sctx_info.magic/size`; `setup_extcontext()` decides which blocks exist based on `SC_USED_FP`, CPU features, and thread “context live” state.
- Important save/restore paths are `protected_save_*_context()` / `protected_restore_*_context()`, which serialize against lazy ownership with `lock_fpu_owner()` / `lock_lbt_owner()`, use hardware save/restore helpers when current task owns the unit, and fall back to copying `current->thread.*`.
- `parse_extcontext()` is ABI-relevant: it walks user-provided extension records by magic/size, rejects short or unknown records with `-EINVAL`, and drives `restore_sigcontext()` feature restoration order (`LASX` before `LSX` before plain `FPU`, plus optional `LBT`).
- Risks/study notes: error paths are subtle because `err` is OR-aggregated across many `__get_user/__put_user` calls; `fcsr_pending()` can convert a restored FP state into a forced `SIGFPE`; and context ordering/size/alignment here is part of the user-visible signal frame ABI.
