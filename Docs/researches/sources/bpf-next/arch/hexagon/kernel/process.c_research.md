# Research: sources/bpf-next/arch/hexagon/kernel/process.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/process.c`
Purpose: thread startup, fork frame setup, idle, wait-channel, and return-to-user work processing. Key items: `start_thread()` zeroes regs and sets usermode PC/SP, `arch_cpu_idle()` calls `__vmwait`, `copy_thread()` builds a child `pt_regs` and `hexagon_switch_stack`, `__get_wchan()` walks saved frame pointers, and `do_work_pending()` handles resched/signals/resume work. Dependencies/integration: tightly connected to `vm_entry.S` return paths, `thread_info`, `do_signal()`, and scheduler hooks. Risks/study: kernel-thread fork path uses `args->fn` via saved `r24/r25`; stack layout must stay aligned with assembly `ret_from_fork`.
