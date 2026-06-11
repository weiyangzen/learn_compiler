# Research: sources/bpf-next/arch/arm/boot/compressed/misc.h

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/misc.h`
- Purpose: header for decompressor-local interfaces and shared globals.
- Important symbols/config: prototypes for `error()`, `decompress_kernel()`, `atags_to_fdt()`, `fdt_check_mem_start()`, `do_decompress()`, plus externs for `free_mem_ptr`, `free_mem_end_ptr`, `input_data`, `input_data_end`.
- Dependencies/integration: shared by `misc.c`, `decompress.c`, DT helpers, and other decompressor C code.
- Risks/study notes: small but central; defines the contract between assembly boot code and C decompressor helpers.
