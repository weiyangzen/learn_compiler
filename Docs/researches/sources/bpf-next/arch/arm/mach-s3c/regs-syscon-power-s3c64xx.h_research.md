# Research: sources/bpf-next/arch/arm/mach-s3c/regs-syscon-power-s3c64xx.h

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/regs-syscon-power-s3c64xx.h`
- Purpose: power/sleep SYSCON register map for S3C64XX, including wake masks, WFI mode selection, domain enable/status bits, wakeup status, and INFORM scratch registers.
- Dependencies/integration: core of suspend/resume and PM-domain logic in `pm-s3c64xx.c`. Risks: masks are “disable” polarity for many wake bits, so callers must reason inversely; `INFORM0` doubles as resume-vector handoff ABI with bootloader/resume code.
