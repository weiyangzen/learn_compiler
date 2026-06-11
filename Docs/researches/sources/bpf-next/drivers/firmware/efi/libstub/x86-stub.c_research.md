# Research: sources/bpf-next/drivers/firmware/efi/libstub/x86-stub.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/x86-stub.c`
- Purpose: full x86 EFI stub entry flow: boot-params creation, option parsing, decompression, initrd/graphics/PCI/quirks/setup_data population, E820 creation, boot-services exit, SEV and 5-level paging handoff.
- Important symbols/config: `efi_stub_entry()`, `efi_pe_entry()`, optional handover entries; helpers for PCI ROM preservation, Apple properties, SMBIOS parsing, memory-range protection, unaccepted memory, decompression, E820 setup, reboot exit.
- Dependencies: large set of x86 headers/macros, decompressor, SEV/SNP helpers, EFI DXE/memory-attribute protocols, many libstub helpers.
- Integration role: x86’s main EFI boot implementation, much richer than the generic FDT path because it must fabricate `boot_params` and x86-specific setup data.
- Risks/study notes: `parse_options()` disables physical KASLR when `mem=`/`memmap=`/`hugepages=` appear; Apple firmware detection hinges on SMBIOS/product strings and vendor string match; `exit_boot()` must preallocate extended E820 storage because no allocation is allowed after final map fetch.
