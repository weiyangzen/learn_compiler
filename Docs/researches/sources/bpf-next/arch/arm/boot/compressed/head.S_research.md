# Research: sources/bpf-next/arch/arm/boot/compressed/head.S

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/head.S`
- Purpose: the core ARM zImage entry/decompressor assembly. It handles state transitions, debug, optional HYP/EFI paths, auto RAM-base detection, appended DTB handling, self-relocation, GOT/BSS fixups, cache/MMU control, decompression, and final kernel handoff.
- Important symbols/config: `start`, `cache_on/off/clean_flush`, `call_cache_fn`, `proc_types`, `wont_overwrite`, `__enter_kernel`, `efi_enter_kernel`, appended-DTB and ATAG-to-FDT logic, plus many CPU-specific cache helpers.
- Dependencies/integration: pulls in `efi-header.S`, optional `hyp-stub.S`, calls `fdt_check_mem_start()`, `atags_to_fdt()`, `decompress_kernel()`, and depends on linker-script symbols from `vmlinux.lds.S`.
- Risks/study notes: this is the most boot-critical file in the subset. The LSB-in-`r4` convention for deferred cache setup, PIC relocation/GOT fixup rules, DTB growth/placement, and per-CPU cache method table are key study points.
