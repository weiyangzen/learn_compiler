# Research: sources/bpf-next/arch/xtensa/kernel/signal.c

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/kernel/signal.c`
- Purpose: Xtensa realtime signal delivery/return, including user sigframe layout, register window flushing, and context save/restore.
- Key symbols/config: `struct rt_sigframe` embeds `siginfo`, `ucontext`, optional coprocessor state, generated `retcode`, and a small window save area. `setup_sigcontext()`/`restore_sigcontext()` serialize `pt_regs`, Xtensa optional/user/coproc regs, and preserve only safe PS bits (`PS_CALLINC_MASK`) on restore.
- Dependencies/integration: tied to Xtensa ABI details (`PS_WOE_MASK`, windowed vs call0 ABI), FDPIC handling, `start_thread()`, altstack helpers, lazy coprocessor context management, and syscall restart semantics in `do_signal()`.
- Risks/study notes: windowed-register spilling and handcrafted syscall trampoline bytes in `gen_return_code()` are ABI-fragile. `xtensa_rt_sigreturn()` trusts user frame contents after `access_ok`/copy checks; any mismatch in sigframe layout or endian encoding breaks userspace signal return.
