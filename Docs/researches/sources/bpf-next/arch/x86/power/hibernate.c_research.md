# Research: sources/bpf-next/arch/x86/power/hibernate.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/power/hibernate.c`
Architecture-specific hibernation header handling and restore-code relocation shared by 32/64-bit paths. Key symbols are `restore_jump_address`, `restore_cr3`, `compute_e820_crc32()`, `arch_hibernation_header_{save,restore}()`, and `relocate_restore_code()`; dependencies include firmware e820 consistency and page-table editing helpers. Risk is correctness of CR3/PCID handling and the e820 checksum gate, which intentionally rejects resume on memory-map mismatch.
