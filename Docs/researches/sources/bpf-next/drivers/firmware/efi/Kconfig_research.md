# Research: sources/bpf-next/drivers/firmware/efi/Kconfig

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/Kconfig`
- Purpose: configuration surface for EFI runtime, stub, capsule, CPER, Apple properties, pstore backend, ESRT/RCI2/OVMF exposure, and related security/runtime behavior.
- Important configuration: `EFI_VARS_PSTORE`, `EFI_SOFT_RESERVE`, `EFI_DXE_MEM_ATTRIBUTES`, `EFI_ZBOOT`, `EFI_ARMSTUB_DTB_LOADER`, `EFI_CAPSULE_LOADER`, `APPLE_PROPERTIES`, `EFI_RCI2_TABLE`, `EFI_DISABLE_RUNTIME`, `OVMF_DEBUG_LOG`, `UNACCEPTED_MEMORY`, `TEE_STMM_EFI`, `EFI_SBAT_FILE`.
- Dependencies: many options hinge on `EFI`, `EFI_STUB`, `X86`, `ACPI`, `OPTEE`, or arch-specific conditions. Several options select helper subsystems like `UCS2_STRING`, `EFI_DEV_PATH_PARSER`, `CRYPTO_LIB_SHA256`.
- Integration role: gates which source files in `drivers/firmware/efi/` and `libstub/` are built, and controls default runtime/security policy.
- Study notes/risk: several options alter boot-time security/perf semantics (`EFI_DISABLE_PCI_DMA`, `RESET_ATTACK_MITIGATION`, `EFI_DISABLE_RUNTIME`); defaults matter because many are enabled implicitly.
