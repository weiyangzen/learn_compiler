# Research: sources/bpf-next/drivers/firmware/efi/cper-arm.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/cper-arm.c`
- Purpose: ARM-specific decoder/printer for CPER processor error sections.
- Important symbols: string tables for register context and error subtypes, `cper_print_arm_err_info()`, `cper_print_proc_arm()`.
- Dependencies: CPER structure definitions, printk/hex dump, generic CPER string helpers from elsewhere.
- Integration role: called by generic `cper.c` when a section GUID identifies an ARM processor error record.
- Risks: trusts nested lengths from firmware records but does validate `section_length`, context sizes, and type bounds. Vendor-specific errors are intentionally skipped for detailed decode.
