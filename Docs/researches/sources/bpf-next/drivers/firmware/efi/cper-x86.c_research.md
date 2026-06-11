# Research: sources/bpf-next/drivers/firmware/efi/cper-x86.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/cper-x86.c`
- Purpose: IA32/x86_64-specific decoder for CPER processor error sections.
- Important symbols: GUID-to-error-type mapping via `cper_get_err_type()`, `print_err_info()`, `print_err_info_ms()`, `cper_print_proc_ia()`.
- Dependencies: CPER/ACPI types, x86 APEI hook `arch_apei_report_x86_error()`, hex dump support.
- Integration role: plugged into generic CPER section printing for `CPER_SEC_PROC_IA`.
- Risks: decoding logic depends on many bitfield macros and structure layout conventions; unknown GUIDs fall back to GUID printing. Context walking uses record-provided counts/sizes without a top-level byte budget check in this file.
