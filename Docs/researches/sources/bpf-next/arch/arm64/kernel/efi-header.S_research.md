# Research: sources/bpf-next/arch/arm64/kernel/efi-header.S

Source group: `group-000731-73a26e393be9`
Grouped report: `Docs/researches/groups/group-000731-73a26e393be9_research.md`

## `sources/bpf-next/arch/arm64/kernel/efi-header.S`
Purpose: emits the PE/COFF/UEFI header embedded at the front of the arm64 kernel image.

Important symbols/configuration:
- `efi_signature_nop`: either emits the fake `"MZ"` opcode (`ccmp`) under `CONFIG_EFI` or an ordinary `nop`.
- `__EFI_PE_HEADER`: constructs PE headers, optional header, section table, debug directory, and BTI metadata.
- Config-sensitive payloads: `CONFIG_EFI`, `CONFIG_DEBUG_EFI`, `CONFIG_ARM64_BTI_KERNEL`.

Dependencies:
- Relies on linker symbols like `__initdata_begin`, `_end`, `__efistub_efi_pe_entry`, `__pecoff_data_size`.
- Pulls constants from PE/COFF headers and arm64 image layout macros.

Integration role:
- Makes the Image bootable by UEFI firmware and optionally advertises debug/BTI properties to loaders and tools.

Risks:
- Offsets/sizes are hand-assembled; linker layout changes can break bootability or tool compatibility.
- Debug directory emission is split between header and `.init.rodata` because PE RVAs require section coverage.

Study notes:
- This file is mostly ABI/format glue. The comments around `MZ` and debug table placement are the non-obvious parts.
