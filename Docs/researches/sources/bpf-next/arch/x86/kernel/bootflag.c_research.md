# Research: sources/bpf-next/arch/x86/kernel/bootflag.c

Source group: `group-000923-a33962e94028`
Grouped report: `Docs/researches/groups/group-000923-a33962e94028_research.md`

## `sources/bpf-next/arch/x86/kernel/bootflag.c`
- Purpose: implements the Simple Boot Flag Specification 2.0 using CMOS storage.
- Important symbols/configuration: `sbf_port`, `sbf_write()`, `sbf_read()`, `sbf_value_valid()`, `sbf_init()`, flag bits `SBF_PNPOS`, `SBF_BOOTING`, `SBF_DIAG`, `SBF_PARITY`, `arch_initcall(sbf_init)`.
- Dependencies: ACPI-provided `sbf_port`, RTC/CMOS I/O (`CMOS_READ/WRITE`, `rtc_lock`), `parity8()`, optional `CONFIG_ISAPNP`.
- Integration role: validates and rewrites the boot flag early in init, clearing reserved/boot/diag bits and optionally setting ISA PnP OS ownership.
- Risks: only active if firmware supplied a CMOS port; parity handling is manual; invalid firmware value is warned about but then overwritten.
- Study notes: runtime behavior is intentionally minimal: read CMOS, validate, normalize bits, write back with corrected parity.
