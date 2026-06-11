# Research: sources/bpf-next/arch/x86/platform/efi/runtime-map.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/efi/runtime-map.c`
Exports the EFI runtime memory map to sysfs as `runtime-map/<n>/` entries, each exposing descriptor fields (`type`, `phys_addr`, `virt_addr`, `num_pages`, `attribute`). It depends on `efi.memmap`, kobject/sysfs infrastructure, and `efi_kobj`; integration is read-mostly observability plus helper APIs `efi_get_runtime_map_*()` and `efi_runtime_map_copy()`. Risk is mostly lifetime/error-path handling around dynamic kobjects and the fact that the exported view is a snapshot of current `efi.memmap`.
