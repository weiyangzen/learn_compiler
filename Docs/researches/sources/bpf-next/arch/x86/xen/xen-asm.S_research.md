# Research: sources/bpf-next/arch/x86/xen/xen-asm.S

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/x86/xen/xen-asm.S`
Purpose: x86 assembly fast paths for Xen PV IRQ flag ops, CR2 reads, hypercall entry, PV trap stubs, IRET, and Xen syscall/sysenter callback entry.
Key pieces: `xen_hypercall_pv`, `xen_irq_{disable,enable}_direct`, `xen_save_fl_direct`, `xen_read_cr2{,_direct}`, generated `xen_pv_trap` stubs, `xen_iret`, and syscall entry trampolines.
Integration/risk/study: directly encodes Xen’s PV ABI stack/register conventions; the most important study items are the custom IRET frame handling and syscall callback frame rewriting for Linux entry code expectations.
