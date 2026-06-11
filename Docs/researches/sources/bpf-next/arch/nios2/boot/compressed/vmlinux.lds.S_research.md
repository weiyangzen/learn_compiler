# Research: sources/bpf-next/arch/nios2/boot/compressed/vmlinux.lds.S

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/nios2/boot/compressed/vmlinux.lds.S`
- Purpose/integration: linker script for the self-decompressing Nios II boot image.
- Key symbols/deps: image start at `(CONFIG_NIOS2_MEM_BASE + CONFIG_NIOS2_BOOT_LINK_OFFSET) | CONFIG_NIOS2_KERNEL_REGION_BASE`, standard `.text/.rodata/.data/.got/.bss` layout, exported markers `_text`, `_etext`, `__bss_start`, `_end`, and `got_len`.
- Study notes: the explicit OR with kernel-region base matches the arch virtual mapping model.
