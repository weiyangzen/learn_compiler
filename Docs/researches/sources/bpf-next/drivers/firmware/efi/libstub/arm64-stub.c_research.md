# Research: sources/bpf-next/drivers/firmware/efi/libstub/arm64-stub.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/arm64-stub.c`
- Purpose: arm64 EFI stub kernel relocation wrapper and entrypoint offset handling for the linked-in stub case.
- Important symbols: `handle_kernel_image()`, `primary_entry_offset()`, `efi_icache_sync()`.
- Dependencies: arm64 image symbols (`_text`, `_edata`, `__inittext_end`, `_end`), KASLR helper `efi_kaslr_relocate_kernel()`, cache maintenance.
- Integration role: computes code/data footprint and delegates actual relocation/KASLR decisions to shared arm64 stub logic.
- Risks: treats bogus `image->image_base` as firmware bug and corrects it locally; reserved size includes BSS/data tail, so callers must not assume image size alone is enough.
