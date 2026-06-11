# Research: sources/bpf-next/arch/x86/kernel/acpi/sleep.h

Source group: `group-000921-b97e6d183cc2`
Grouped report: `Docs/researches/groups/group-000921-b97e6d183cc2_research.md`

## `sources/bpf-next/arch/x86/kernel/acpi/sleep.h`
- Purpose: shared declarations for the x86 ACPI suspend/wakeup implementation spanning C and assembly.
- Important symbols/config: exported globals `saved_video_mode`, `saved_magic`, `wake_sleep_flags`; entry points `wakeup_long64()`, `do_suspend_lowlevel()`, `x86_acpi_suspend_lowlevel()`, `x86_acpi_enter_sleep_state()`.
- Dependencies: low-level wakeup assembly and ACPI sleep code.
- Integration role: ABI boundary between `sleep.c` and the architecture-specific assembly wakeup paths.
- Risks: this header is effectively part of a hand-maintained C/asm ABI, so symbol names and calling conventions must stay in sync.
- Study notes: small file, but every declaration matters because most are consumed across language boundaries.
