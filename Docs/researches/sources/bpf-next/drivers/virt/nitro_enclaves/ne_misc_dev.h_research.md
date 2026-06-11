# Research: sources/bpf-next/drivers/virt/nitro_enclaves/ne_misc_dev.h

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/nitro_enclaves/ne_misc_dev.h`
- Purpose: shared internal declarations for Nitro Enclaves miscdevice side.
- Important symbols: `struct ne_mem_region`, `struct ne_enclave`, `enum ne_state`, `struct ne_devs`, global `ne_devs`.
- Integration role: `ne_enclave` is the cross-file state carrier between ioctl paths, event handling, and PCI callbacks.
- Risks/study notes: comments document the invariants worth tracking in code: `threads_per_core` models whole-core ownership, `vcpu_ids` tracks actually donated CPUs, and `state` uses `U16_MAX` for stopped.
