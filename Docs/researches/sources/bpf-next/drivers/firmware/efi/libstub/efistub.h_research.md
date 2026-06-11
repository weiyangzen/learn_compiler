# Research: sources/bpf-next/drivers/firmware/efi/libstub/efistub.h

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/efistub.h`
- Purpose: core header for libstub, defining protocol wrappers, mixed-mode-safe access macros, EFI protocol/layout types, logging helpers, and cross-file function contracts.
- Important symbols/config: `efi_table_attr`, `efi_fn_call`, `efi_call_proto`, `efi_bs_call`, `efi_rt_call`; log macros; allocation constants; `EFI_MMAP_NR_SLACK_SLOTS`; protocol unions for boot/runtime/file/GOP/PCI/TPM/CC; many extern stub entry points.
- Dependencies: Linux EFI/core headers and arch `asm/efi.h`; assumes mixed-mode support may override accessor macros.
- Integration role: ABI surface tying all libstub implementation files together; also exposes structures shared with arch-specific stub code and runtime kernel code.
- Risks/study notes: many unions intentionally mirror firmware ABI exactly, so packing/layout correctness matters; `__init` is explicitly undefined to avoid section-name breakage inside stub builds.
