# Research: sources/bpf-next/arch/x86/include/asm/uv/bios.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/uv/bios.h`
Purpose: firmware interface definitions for SGI/HPE UV systems, including BIOS command IDs, system-table formats, topology objects, and wrapper function declarations.

Important symbols/configuration: `enum uv_bios_cmd` identifies BIOS calls; `struct uv_systab` describes the EFI runtime callback table and typed subentries; `uv_gam_parameters`, `uv_gam_range_entry`, `uv_arch_type_entry`, `uv_bios_hub_info`, and `uv_bios_port_info` model firmware-discovered topology. Numerous wrapper prototypes expose BIOS services such as serial-number info, frequency base, heap/object enumeration, topology retrieval, and VGA targeting.

Dependencies/integration: depends on EFI, RTC, errno values, sysfs kobject exposure, and UV platform code. `uv_systab` and `__efi_uv_runtime_lock` show this is tightly tied to EFI runtime services.

Risks/study notes: firmware table versions (`UV_SYSTAB_VERSION_*`) and entry typing are compatibility-critical. `struct uv_systab` uses a variadic EFI callback pointer and a flexible entry array, so offset interpretation must be exact.
