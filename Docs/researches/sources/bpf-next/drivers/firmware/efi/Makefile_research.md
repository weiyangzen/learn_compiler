# Research: sources/bpf-next/drivers/firmware/efi/Makefile

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/Makefile`
- Purpose: build wiring for the EFI core, runtime wrappers, arch runtime pieces, sysfs table exporters, capsule support, early console, CPER decoders, and libstub subtree.
- Important build rules: core `obj-$(CONFIG_EFI)` includes `efi.o vars.o reboot.o memattr.o tpm.o memmap.o`; arch-specific `efi-init.o` plus runtime objects for ARM/ARM64/RISC-V; `subdir-$(CONFIG_EFI_STUB) += libstub`.
- Dependencies/config tie-ins: each object is keyed directly to Kconfig symbols like `CONFIG_EFI_ESRT`, `CONFIG_APPLE_PROPERTIES`, `CONFIG_OVMF_DEBUG_LOG`, `CONFIG_TEE_STMM_EFI`.
- Integration role: defines the composition of the firmware subsystem and isolates stub code in `libstub/`.
- Risk/study notes: `runtime-wrappers.o` explicitly disables KASAN instrumentation, a clue that runtime service mappings can violate normal kernel addressability assumptions.
