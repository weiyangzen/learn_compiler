# Research: sources/bpf-next/arch/riscv/include/asm/set_memory.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/set_memory.h`
API for changing kernel/direct-map page attributes. Under `CONFIG_MMU` it declares RW/RO/X/NX setters, `set_kernel_memory()`, direct-map validity helpers, and `kernel_page_present`; without MMU they stub out. It also defines section/PECOFF alignment constants influenced by `CONFIG_STRICT_KERNEL_RWX`; integration is module/text protection and linear-map management.
