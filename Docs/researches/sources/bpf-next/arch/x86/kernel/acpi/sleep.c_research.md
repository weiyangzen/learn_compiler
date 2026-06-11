# Research: sources/bpf-next/arch/x86/kernel/acpi/sleep.c

Source group: `group-000921-b97e6d183cc2`
Grouped report: `Docs/researches/groups/group-000921-b97e6d183cc2_research.md`

## `sources/bpf-next/arch/x86/kernel/acpi/sleep.c`
- Purpose: x86-specific ACPI suspend-to-RAM plumbing, especially preparation of the low-memory wakeup path and CPU state snapshot before entering S3.
- Important symbols/config: `acpi_get_wakeup_address()`, `x86_acpi_enter_sleep_state()`, `x86_acpi_suspend_lowlevel()`, `acpi_realmode_flags`, `acpi_sleep_setup()` boot parser.
- Dependencies: real-mode wakeup header/layout, GDT/MSR/CR register save helpers, tracing pause/unpause, SMP startup state on 64-bit, hypervisor-sensitive S4 signature policy.
- Integration role: provides the `acpi_suspend_lowlevel` function pointer used by ACPI core to enter the architecture-specific suspend/resume path.
- Risks: tightly coupled to real-mode wakeup structures and assembly restore paths; 32-bit and 64-bit behavior diverges significantly; writes into `current->thread.sp` on 64-bit SMP are intentional but subtle.
- Study notes: read together with `sleep.h` and `wakeup_{32,64}.S`; the C code prepares headers and magic values, then `do_suspend_lowlevel()` handles actual suspend/resume control flow.
