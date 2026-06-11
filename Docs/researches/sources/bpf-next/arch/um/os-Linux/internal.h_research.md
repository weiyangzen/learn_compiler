# Research: sources/bpf-next/arch/um/os-Linux/internal.h

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/os-Linux/internal.h`
Purpose: local coordination header for host-side UML internals. Important symbols: declarations for `scan_elf_aux()`, `check_tmpexec()`, `signals_enabled`, `timer_alarm_pending()`, stub wait helpers, and `IPI_SIGNAL`. Dependencies: includes `mm_id.h`, `stub-data.h`, `signal.h`. Integration role: exposes only the small cross-file hooks needed inside `os-Linux/*` and `os-Linux/skas/*`. Risks/study notes: `IPI_SIGNAL` hardcodes `SIGRTMIN`, so real-time signal availability/usage is an ABI assumption across host-side SMP code.
