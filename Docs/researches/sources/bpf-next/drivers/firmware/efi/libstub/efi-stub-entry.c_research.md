# Research: sources/bpf-next/drivers/firmware/efi/libstub/efi-stub-entry.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/efi-stub-entry.c`
- Purpose: generic PE/COFF EFI entrypoint for non-x86 EFI stub flows.
- Important symbols: `efi_pe_entry()`, `alloc_primary_display()`, `kernel_image_offset`, `kernel_image_addr()`.
- Dependencies: EFI loaded image protocol, stub helpers `efi_handle_cmdline()`, `handle_kernel_image()`, `efi_stub_common()`, optional primary display handoff storage.
- Integration role: top-level control flow from firmware into the Linux EFI stub: validate system table, fetch command line, relocate kernel, run common stub path, free temporary allocations.
- Risks: lifetime of `image_addr`/`reserve_addr` cleanup depends on `efi_stub_common()` semantics; this file assumes those frees are correct even on failure paths after relocation.
