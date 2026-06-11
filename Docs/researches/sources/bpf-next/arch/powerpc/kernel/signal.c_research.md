# Research: sources/bpf-next/arch/powerpc/kernel/signal.c

Source group: `group-000824-bfc53f0098eb`
Grouped report: `Docs/researches/groups/group-000824-bfc53f0098eb_research.md`

## `sources/bpf-next/arch/powerpc/kernel/signal.c`
- Purpose: common PowerPC signal-delivery/resume logic plus FP/VSX state copy helpers and transactional-memory-aware signal stack handling.
- Important symbols: `copy_fpr_*`, `copy_vsx_*`, and TM variants marshal thread FP/VSX/checkpointed state; `get_sigframe()` computes aligned signal-frame placement; `check_syscall_restart()` implements restart rules for syscall traps and SCV; `do_signal()` performs actual delivery; `do_notify_resume()` handles pending user-mode work; `get_tm_stackpointer()` switches to checkpointed SP during active TM transactions.
- Dependencies: generic signal core, usercopy, PowerPC trap/syscall helpers, breakpoints, rseq, livepatch, uprobes, and TM support macros.
- Integration role: bridges generic Linux signal logic with PowerPC register conventions, restart semantics, and TM/VSX state layouts.
- Risks: restart behavior differs between classic syscall trap and SCV; TM handling is subtle because writing a signal frame onto speculative stack memory would corrupt rollback semantics; hardware breakpoints must be re-enabled around delivery.
- Study notes: the TM-specific stack-pointer logic is the most architecture-specific part; it explains why signal delivery on PowerPC must sometimes use checkpointed rather than current GPR1.
