# Research: sources/bpf-next/arch/hexagon/kernel/vm_ops.S

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/vm_ops.S`
Purpose: callable wrappers around Hexagon VM trap instructions. Key items: entry points like `__vmrte`, `__vmsetvec`, `__vmsetie`, `__vmgettime`, `__vmwait`, `__vmstart`, `__vmstop`, `__vmclrmap`, and `__vmnewmap` mostly just issue `trap1` and return. Dependencies/integration: used throughout boot, scheduling, time, IRQ, and MM code. Risks/study: wrappers preserve a simple C ABI, but semantics are entirely delegated to the VM.
