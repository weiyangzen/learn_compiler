# Research: sources/bpf-next/arch/x86/include/asm/trapnr.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/trapnr.h`
Purpose: enumerates event-type codes used by FRED/VMX/SVM and the canonical x86 trap numbers.

Important symbols/configuration: `EVENT_TYPE_*` constants map virtualization/entry encodings; `X86_TRAP_*` constants assign exception vector numbers such as `DE`, `DB`, `NMI`, `GP`, `PF`, `VE`, `CP`, `VC`, and `IRET`.

Dependencies/integration: consumed by low-level entry/trap code, virtualization code, and debugging/reporting paths.

Risks/study notes: these constants are hard architectural definitions and should be treated as stable ABI. Comments distinguish subtly different software vs hardware exception classes, which matters for virtualization/event injection code.
