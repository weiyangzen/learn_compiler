# Research: sources/bpf-next/drivers/firmware/efi/riscv-runtime.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/riscv-runtime.c`
- Purpose: enable EFI runtime services on RISC-V by remapping runtime regions and switching into an EFI-specific page table around calls.
- Important symbols/config: `efi_virtmap_init()`, `riscv_enable_runtime_services()`, `arch_efi_call_virt_setup()/teardown()`, `riscv_dmi_init()`.
- Dependencies: EFI memmap remap, `efi_create_mapping()`, `efi_memattr_apply_permissions()`, MM context switching, DMI setup.
- Integration role: kernel runtime half of the RISC-V EFI story, consuming the virtual addresses installed by the stub.
- Risks/study notes: runtime services are disabled if any runtime descriptor has `virt_addr == U64_MAX`; soft-reserved EFI memory is also surfaced into the iomem resource tree.
