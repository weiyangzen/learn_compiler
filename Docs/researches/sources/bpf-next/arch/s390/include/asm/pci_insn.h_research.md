# Research: sources/bpf-next/arch/s390/include/asm/pci_insn.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/pci_insn.h`
Instruction-level zPCI operations and control-block layouts. It declares PCI instruction status/condition codes, load/store address-space IDs, modify-function-control opcodes, the packed `struct zpci_fib`, interruption-information block formats, static key `have_mio`, and low-level helpers like `zpci_mod_fc()`, `zpci_load()`, `zpci_store()`, `zpci_set_irq_ctrl()`. Integration is the lowest software layer above zPCI hardware instructions; risk is exact bitfield layout and duplicate `ZPCI_FIB_FC_*` macro definitions, which are harmless but noisy.
