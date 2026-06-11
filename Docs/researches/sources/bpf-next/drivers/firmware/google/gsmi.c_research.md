# Research: sources/bpf-next/drivers/firmware/google/gsmi.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/google/gsmi.c`
Purpose: Google SMI firmware interface driver, covering event logging, configuration clearing, panic/oops/reboot reason logging, optional S0ix suspend/resume logging, and an EFI variable backend on supported platforms. Important symbols are GSMI command/result codes, `gsmi_exec()`, preallocated 32-bit-address buffers, sysfs attributes/bin file, notifier callbacks, `gsmi_system_valid()`, and EFI ops under `CONFIG_EFI`. Dependencies: ACPI FADT SMI command port, DMI gating, x86 inline asm, firmware sysfs, reboot/panic notifier chains, and efivars registration. Integration role: firmware-management bridge for Google/coreboot x86 platforms, and potentially an efivars provider. Risks/study notes: SMI communication is serialized with a spinlock and depends on firmware-specific handshake semantics; many operations may run in crash contexts, hence early buffer allocation and non-sleeping design.
