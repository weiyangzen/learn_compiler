# Research: sources/bpf-next/arch/powerpc/platforms/ps3/smp.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/ps3/smp.c`
- Purpose: PS3 SMP/IPI glue that maps generic PPC SMP messages onto PS3 event receive ports.
- Important symbols/config: per-CPU `ps3_ipi_virqs[4]` indexed by `PPC_MSG_*`; `BUILD_BUG_ON()` enforces numeric identity between generic message enums and local array layout. `ps3_smp_ops` supplies `.probe`, `.message_pass`, and `.kick_cpu`.
- Dependencies/integration: uses PS3 event infrastructure (`ps3_event_receive_port_setup/destroy`, `ps3_send_event_locally`, `ps3_register_ipi_irq`, `ps3_register_ipi_debug_brk`) and generic SMP helpers (`smp_request_message_ipi`, `smp_generic_kick_cpu`).
- Risks/study notes: probe loop is hard-coded for CPUs `0..1`, matching PS3’s two PPE threads but making the assumption explicit. Failed port setup/request leaves some `virqs[]` zeroed; later cleanup tolerates that.
