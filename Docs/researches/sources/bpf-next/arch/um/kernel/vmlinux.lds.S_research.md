# Research: sources/bpf-next/arch/um/kernel/vmlinux.lds.S

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/vmlinux.lds.S`
Purpose: thin wrapper selecting static vs dynamic UML linker script. Important configuration: defines `RUNTIME_DISCARD_EXIT`, `KERNEL_STACK_SIZE`, includes `uml.lds.S` or `dyn.lds.S` based on `CONFIG_LD_SCRIPT_STATIC`. Dependencies: kernel stack order config. Integration role: top-level linker-script entry used during UML kernel link. Risks/study notes: very small, but config choice changes the whole image layout strategy.
