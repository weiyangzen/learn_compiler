# Research: sources/bpf-next/usr/initramfs_data.S

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/usr/initramfs_data.S`
Assembler wrapper that embeds the generated/compressed initramfs blob with `.incbin`. Important exported symbol is `__initramfs_size`, emitted as `.quad` or `.long` depending on `CONFIG_64BIT`; this is ABI/linker-visible data for early boot.
