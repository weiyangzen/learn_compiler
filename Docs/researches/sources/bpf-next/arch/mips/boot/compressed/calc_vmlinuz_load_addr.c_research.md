# Research: sources/bpf-next/arch/mips/boot/compressed/calc_vmlinuz_load_addr.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/boot/compressed/calc_vmlinuz_load_addr.c`
Purpose: host tool that computes a safe load address for the compressed kernel image after the uncompressed `vmlinux.bin`. Important symbols: `main()`, `stat()`, parsing hex load address, 64 KiB alignment logic. Integration: used by compressed boot Makefile when `CONFIG_ZBOOT_LOAD_ADDRESS` is not fixed. Risks/study notes: alignment formula always adds padding even when already aligned, so the result is strictly above the end of `vmlinux.bin`.
