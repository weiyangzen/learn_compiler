# Research: sources/bpf-next/arch/riscv/kernel/usercfi.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/usercfi.c`
Implements user-facing CFI/shadow-stack control and the `map_shadow_stack` syscall. It manages per-task flags for backward-edge shadow stacks and forward-edge landing-pad enforcement, allocates/frees user shadow stacks, saves/restores shadow-stack tokens, and exposes prctl-style control helpers.

Important symbols include `is_shstk_enabled()`, `set_shstk_status()`, `set_indir_lp_status()`, `save_user_shstk()`, `restore_user_shstk()`, `allocate_shadow_stack()`, `shstk_alloc_thread_stack()`, `shstk_release()`, and the arch prctl helpers for querying/enabling/locking both features. `amo_user_shstk()` uses the `ssamoswap.d` instruction under `zicfiss` to safely manipulate shadow-stack memory; restore tokens are built from the shadow-stack address itself.

Integration role is with clone/exec/fork paths, signal save/restore, ptrace regsets, trap handling, and VDSO selection. Risks are ABI/security-sensitive: incorrect token logic or envcfg updates would weaken CFI guarantees. Study note: `set_shstk_status()` and `set_indir_lp_status()` directly write `CSR_ENVCFG`, not just cached thread state.
