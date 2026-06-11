# Research: sources/bpf-next/drivers/firmware/efi/libstub/loongarch-stub.h

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/loongarch-stub.h`
- Purpose: tiny header exporting `kernel_entry_address()` for LoongArch stub consumers.
- Important symbols/config: declaration only.
- Dependencies: `efi_loaded_image_t`.
- Integration role: lets `loongarch.c` call either the weak default or the relocation-aware override from `loongarch-stub.c`.
- Risks/study notes: no additional logic; important only because entrypoint derivation differs between zboot-like and normal images.
