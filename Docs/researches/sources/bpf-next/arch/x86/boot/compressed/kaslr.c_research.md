# Research: sources/bpf-next/arch/x86/boot/compressed/kaslr.c

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/kaslr.c`
- Purpose: compressed-boot KASLR implementation for choosing randomized physical and virtual kernel placement, including entropy gathering and free-memory slot discovery.
- Important symbols/configuration: `get_boot_seed()`, `choose_random_location()`, `mem_avoid[]`, `immovable_mem`, `mem_limit`, `process_efi_entries()`, `process_e820_entries()`, `process_kho_entries()`, `find_random_phys_addr()`, `find_random_virt_addr()`.
- Dependencies/integration: includes generic `../../lib/kaslr.c`, uses command-line parsing, ACPI immovable-memory enumeration, EFI memory map parsing, setup_data walking, and boot params/initrd/cmdline metadata from `misc.c`.
- Integration role: decides where the decompressor should place the decompressed kernel and sets `KASLR_FLAG` in boot params.
- Risks: only supports up to four `memmap=` avoid regions; slot accounting is capped at `MAX_SLOT_AREA`; several firmware/EFI assumptions can disable KASLR rather than fail boot; memory-hotremove handling depends on SRAT parsing.
- Study notes: avoided regions include the entire decompressor working range, initrd, command line, boot params, setup_data, and optional memmap-reserved regions; on x86_64 virtual randomization is separate from physical.
