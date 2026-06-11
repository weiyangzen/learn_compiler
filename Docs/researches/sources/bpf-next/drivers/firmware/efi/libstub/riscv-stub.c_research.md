# Research: sources/bpf-next/drivers/firmware/efi/libstub/riscv-stub.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/riscv-stub.c`
- Purpose: RISC-V kernel-image sizing/relocation helpers and instruction-cache sync.
- Important symbols/config: `stext_offset()`, `handle_kernel_image()`, `efi_icache_sync()`.
- Dependencies: linker symbols `_start/_edata/_end/__init_text_end`, KASLR relocation helpers.
- Integration role: prepares relocated image for the RISC-V EFI boot path and tells `riscv.c` where the true text entry lies when embedded in a PE/COFF wrapper.
- Risks/study notes: `stext_offset()` is necessary because the EFI file header is not part of the in-memory loaded image when built into the kernel proper.
