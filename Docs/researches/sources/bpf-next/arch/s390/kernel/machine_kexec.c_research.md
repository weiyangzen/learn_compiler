# Research: sources/bpf-next/arch/s390/kernel/machine_kexec.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/machine_kexec.c`
Purpose: runtime kexec/kdump execution path for s390, including crash reserved-memory protection and the final reset-and-jump sequences.

Important symbols/configuration: `machine_kexec_prepare()` copies `relocate_kernel` into the control code page for normal kexec; crash path `__machine_kdump()` stores CPU state and tail-calls `store_status(__do_machine_kdump, image)`; `machine_kexec()` validates kdump purgatory checksums and dispatches via `smp_call_ipl_cpu`.

Dependencies: reboot/reset helpers (`s390_reset_system`, `diag10_range`), purgatory entrypoint, absolute lowcore storage, crashkernel reservation `crashk_res`, CPU/vector/guarded-storage save helpers, SCLP IPLCC flag.

Integration role: pairs with the kexec-file/image loaders; `machine_crash_shutdown()` publishes the active reIPL block for crash consumers.

Risks: kdump path is highly order-sensitive around reset, prefix handling, and copying save areas to absolute zero; `machine_shutdown()` and `machine_kexec_cleanup()` are empty, so cleanup assumptions live elsewhere.

Study notes: separate the crash path from the normal path; `__do_machine_kexec()` executes the relocation stub after reset, while kdump jumps into purgatory directly.
