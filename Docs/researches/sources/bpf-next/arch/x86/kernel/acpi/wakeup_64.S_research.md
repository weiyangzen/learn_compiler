# Research: sources/bpf-next/arch/x86/kernel/acpi/wakeup_64.S

Source group: `group-000921-b97e6d183cc2`
Grouped report: `Docs/researches/groups/group-000921-b97e6d183cc2_research.md`

## `sources/bpf-next/arch/x86/kernel/acpi/wakeup_64.S`
- Purpose: 64-bit suspend/resume assembly path that snapshots registers/CR state, calls into ACPI S3, and restores the machine on wake or failure.
- Important symbols/config: `wakeup_long64`, `do_suspend_lowlevel`, saved scalars `saved_rip`, `saved_rsp`, `saved_rbp`, `saved_rbx`, `saved_magic`.
- Dependencies: pt-regs layout offsets, processor save/restore helpers, `x86_acpi_enter_sleep_state`, optional KASAN stack unpoisoning.
- Integration role: the 64-bit counterpart to `wakeup_32.S`, paired with `sleep.c` to resume the original kernel context from low-memory wakeup code.
- Risks: restoring CR0/CR2/CR3/CR4 and flags must happen in the correct order; magic mismatch traps forever; stack handling is delicate because execution starts in low memory then jumps back to restored kernel context.
- Study notes: unlike 32-bit, this path stores a fuller pseudo-`pt_regs` snapshot in `saved_context`; the resume label also doubles as the failure path if S3 entry returns immediately.
