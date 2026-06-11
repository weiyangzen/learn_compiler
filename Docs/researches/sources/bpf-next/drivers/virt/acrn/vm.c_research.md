# Research: sources/bpf-next/drivers/virt/acrn/vm.c

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/acrn/vm.c`
- Purpose: VM lifecycle wrapper for ACRN create/destroy plus MSI injection helper.
- Important symbols: global `acrn_vm_list`, `acrn_vm_list_lock`, `acrn_vm_create()`, `acrn_vm_destroy()`, `acrn_msi_inject()`.
- Dependencies/integration: creation wires together I/O requests, ioeventfd, irqfd, and global VM registration; destruction unwinds those plus monitor page and RAM mappings.
- Risks: destroy order matters because global VM list is visible to I/O dispatch worker; if intermediate init succeeds and a later init fails, callers rely on this file’s unwind coverage; `acrn_msi_inject()` allocates in atomic context and can fail under pressure.
- Study notes: this file is the hub tying the ACRN submodules together.
