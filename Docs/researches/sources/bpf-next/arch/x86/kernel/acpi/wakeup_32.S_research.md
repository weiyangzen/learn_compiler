# Research: sources/bpf-next/arch/x86/kernel/acpi/wakeup_32.S

Source group: `group-000921-b97e6d183cc2`
Grouped report: `Docs/researches/groups/group-000921-b97e6d183cc2_research.md`

## `sources/bpf-next/arch/x86/kernel/acpi/wakeup_32.S`
- Purpose: 32-bit suspend/resume assembly path for saving minimal processor context, entering ACPI S3, and restoring execution after wake.
- Important symbols/config: `wakeup_pmode_return`, `do_suspend_lowlevel`, saved state symbols like `saved_magic`, `saved_eip`, `saved_idt`, `saved_ldt`, `saved_context_*`.
- Dependencies: segment selectors, saved processor state helpers, `x86_acpi_enter_sleep_state`, processor restore routines.
- Integration role: resumes protected-mode execution after firmware wakeup and underpins `x86_acpi_suspend_lowlevel()` on 32-bit.
- Risks: uses a magic-value guard and infinite loop on mismatch; relies on exact saved register/global layout; no safety net if saved state is corrupted.
- Study notes: two main phases: `save_registers`/sleep entry and `wakeup_pmode_return`/resume. The `.data` symbols are part of the runtime protocol with C code and other assembly.
