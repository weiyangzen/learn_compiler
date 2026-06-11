# Research: sources/bpf-next/drivers/firmware/efi/arm-runtime.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/arm-runtime.c`
- Purpose: ARM/arm64 runtime-service enablement. Builds a dedicated `efi_mm`, maps runtime regions, applies permissions, and turns on runtime calls after boot services exit.
- Important symbols: `efi_virtmap_init()`, `arm_enable_runtime_services()`, `efi_virtmap_load()/unload()`, `arm_dmi_init()`.
- Dependencies: EFI memory map iteration, arch mapping helpers (`efi_create_mapping`, `efi_set_pgd`), memattr permission application, `efi_native_runtime_setup()`, optional DMI on ARM via UEFI.
- Integration role: the ARM-side handoff from early EFI presence to usable runtime services, plus early DMI initialization needed by later arch initcalls.
- Risks: if any runtime descriptor has `virt_addr == U64_MAX` or mapping creation fails, runtime is disabled. Soft-reserved resource insertion is best-effort and can leak allocated `resource` structs if later code never consumes them.
