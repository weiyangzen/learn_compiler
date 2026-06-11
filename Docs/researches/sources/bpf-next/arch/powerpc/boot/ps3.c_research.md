# Research: sources/bpf-next/arch/powerpc/boot/ps3.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/ps3.c`
Purpose: standalone PS3 bootwrapper flow. Key symbols: LV1 function declarations, local `cmdline` section, `prep_cmdline()`, `ps3_exit()`, `ps3_repository_read_rm_size()`, `ps3_copy_vectors()`, `platform_init()`. Dependencies: LV1 hvcall wrappers, DT ops, linker-provided kernel/reset sections. Role: reads repository state for RAM size, fixes `/memory`, optionally exports attached initrd, finalizes the DT, copies reset vectors to 0x100, then jumps straight to kernel address 0. Risks/study: this bypasses generic `start()` entirely and has stubbed console output (`ps3_console_write` is empty), so diagnostics are limited.
