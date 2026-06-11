# Research: sources/bpf-next/arch/xtensa/kernel/smp.c

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/kernel/smp.c`
- Purpose: SMP CPU bring-up, hotplug, inter-processor interrupts, and global TLB/cache shootdown wrappers.
- Key symbols/config: `ipi_init()`, `boot_secondary()`, `__cpu_up()`, hotplug hooks, and `ipi_interrupt()` implement the control plane. `enum ipi_msg_type` covers reschedule/call-function/CPU-stop; `send_ipi_message()` writes platform message registers.
- Dependencies/integration: requires Xtensa SMP hardware (`S32C1I`, `MPSCORE`, `MIPISET/MIPICAUSE`, `SYSCFGID`), trap/MMU init on secondaries, scheduler APIs, and `on_each_cpu()` for TLB/cache maintenance.
- Risks/study notes: boot/hotplug handshakes rely on shared globals plus explicit barriers and cache maintenance; subtle ordering bugs are plausible. The file also centralizes flush fanout, so correctness of local cache/TLB primitives directly affects system-wide coherency.
