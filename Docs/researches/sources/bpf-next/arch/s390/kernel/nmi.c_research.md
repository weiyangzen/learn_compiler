# Research: sources/bpf-next/arch/s390/kernel/nmi.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/nmi.c`
Purpose: s390 machine-check/NMI handling, including emergency stop-and-print for unrecoverable damage, register-validity checks, guest reinjection support, and deferred post-NMI work.

Important symbols/configuration: per-CPU `cpu_mcck`; `nmi_alloc_mcesa_*` manage machine-check extended save areas; `s390_do_machine_check()` is the main low-level handler; `s390_handle_mcck()` processes deferred conditions; `s390_handle_damage()` prints state through SCLP and halts.

Dependencies: lowcore machine-check save areas, control registers, CPU flags like `CIF_MCCK_GUEST`, KVM/SIE structures, STP/crw/vtime hooks, emergency printing via SCLP, signal delivery for recoverable user damage.

Integration role: tied to machine-check entry code; cooperates with KVM guest execution, crash/diagnostic flows, and deferred handler scheduling.

Risks: many branches are fatal by design; `nmi_registers_valid()` intentionally reconstructs some registers and rejects others, so guest/kernel/user contexts diverge sharply; IPD retry throttling (`MAX_IPD_COUNT`, `MAX_IPD_TIME`) is global static state and affects survivability.

Study notes: split the logic into immediate-fatal checks, guest reinjection/backup, and deferred flags (`channel_report`, `warning`, `stp_queue`, `kill_task`).
