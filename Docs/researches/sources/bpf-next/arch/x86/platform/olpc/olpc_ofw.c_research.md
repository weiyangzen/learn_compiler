# Research: sources/bpf-next/arch/x86/platform/olpc/olpc_ofw.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/olpc/olpc_ofw.c`
Low-level Open Firmware callback interface support: detects the OFW CIF pointer from boot params, reserves firmware memory, installs the OFW PDE into the kernel page tables, and serializes CIF calls with `ofw_lock`. Key symbols are `olpc_ofw_cif`, `setup_olpc_ofw_pgd()`, `__olpc_ofw()`, and `olpc_ofw_detect()`. Risks are obvious: direct cross-firmware calls in 32-bit protected mode, manual page-table grafting, and strict assumptions on CIF address placement.
