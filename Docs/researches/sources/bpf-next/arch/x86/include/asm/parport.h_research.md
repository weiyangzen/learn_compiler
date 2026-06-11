# Research: sources/bpf-next/arch/x86/include/asm/parport.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/parport.h`
Very small compatibility wrapper that aliases non-PCI parallel-port probing to ISA probing via `parport_pc_find_nonpci_ports()`. Integration role: arch glue for parport discovery. Risk is minimal; semantics are entirely delegated to `parport_pc_find_isa_ports()`.
