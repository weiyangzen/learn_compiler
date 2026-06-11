# Research: sources/bpf-next/arch/sparc/kernel/process.c

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/process.c`
- Purpose: syscall front-end wrappers for `fork`, `vfork`, `clone`, and `clone3` on SPARC, translating register ABI into `kernel_clone_args`.
- Important symbols: `sparc_fork()`, `sparc_vfork()`, `sparc_clone()`, `sparc_clone3()`, `synchronize_user_stack()`, `kernel_clone()`, `sys_clone3()`.
- Key behavior: `fork`/`vfork` always reuse the parent frame pointer stack; `clone` decodes flags from `UREG_I0`, TLS from `UREG_I3`, and conditionally takes a user-supplied child stack from `UREG_I1`.
- Dependencies/integration: tightly coupled to SPARC register conventions (`UREG_*`), `copy_thread()` semantics, and `CONFIG_COMPAT` pointer translation for 32-bit tasks.
- Risks/study notes: all three classic clone paths restore `UREG_I1` on restartable error because `copy_thread()` may clobber `%o1`; `pidfd` and `parent_tid` both come from `UREG_I2`, so ABI interpretation matters.
