# Research: sources/bpf-next/arch/x86/boot/compressed/misc.c

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/misc.c`
- Purpose: central decompressor runtime: console output, allocator setup, kernel decompression, ELF segment extraction, relocation processing, early KASLR/ACPI/EFI/confidential-computing setup, and final handoff to the decompressed kernel entry.
- Important symbols/configuration: `boot_params_ptr`, `free_mem_ptr`, `__putstr/__puthex/__putdec`, `handle_relocations()`, `parse_elf()`, `decompress_kernel()`, `parse_mem_encrypt()`, `extract_kernel()`, exported size constants `kernel_text_size`, `kernel_total_size`, etc.
- Dependencies/integration: includes decompressor backends based on `CONFIG_KERNEL_*`; uses `voffset.h`, `error.c`, `cmdline.c`, ACPI/EFI helpers, `choose_random_location()`, `init_unaccepted_memory()`, `accept_memory()`, `cleanup_exception_handling()`, and bootparam sanitization.
- Integration role: this is the main C entrypoint called from `head_32.S`/`head_64.S`; it decides output placement, initializes debug I/O, finds RSDP, accepts memory if needed, decompresses and relocates the payload, then returns the final kernel entry address.
- Risks: static pointers in this file are dangerous by design because the code is PIC-relocated without normal relocation processing; relocation walker trusts appended relocation tables; ELF parsing only handles `PT_LOAD`; many fatal checks hard-stop boot.
- Study notes: debug output uses both serial and VGA text memory unless SEV-ES disables screen output; `extract_kernel()` clears transient `KASLR_FLAG` before sanitizing boot params, then sets it again only if KASLR is chosen.
