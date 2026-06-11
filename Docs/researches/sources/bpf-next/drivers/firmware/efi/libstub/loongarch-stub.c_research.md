# Research: sources/bpf-next/drivers/firmware/efi/libstub/loongarch-stub.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/loongarch-stub.c`
- Purpose: LoongArch-specific kernel image relocation and entrypoint calculation helpers.
- Important symbols/config: `efi_relocate_kernel()`, `handle_kernel_image()`, `kernel_entry_address()`, external `kernel_asize/kernel_fsize/kernel_entry`.
- Dependencies: low allocator, cache sync hook, preferred-address macro, LoongArch image metadata.
- Integration role: prepares a verbatim relocated kernel image for the LoongArch EFI boot path and computes runtime entry offset relative to relocated base.
- Risks/study notes: relocation does not apply relocations, it only copies bytes; preferred-address allocation is attempted first, then low allocation above minimum.
