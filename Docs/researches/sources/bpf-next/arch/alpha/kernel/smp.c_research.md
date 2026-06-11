# Research: sources/bpf-next/arch/alpha/kernel/smp.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/smp.c`
- Alpha SMP bring-up, IPI dispatch, and cross-CPU TLB/icache maintenance. It boots secondaries via HWRPB/SRM console messaging and wires architecture-specific IPI behavior into generic SMP code.
- Important symbols: `cpu_data[]`, `ipi_data[]`, `smp_callin`, `setup_smp`, `smp_prepare_cpus`, `__cpu_up`, `handle_ipi`, `send_ipi_message`, `smp_imb`, `flush_tlb_*`; IPI types `IPI_RESCHEDULE`, `IPI_CALL_FUNC`, `IPI_CPU_STOP`.
- Dependencies/integration: depends on firmware-owned HWRPB/percpu blocks, Alpha PAL/HWPCB setup, machine-vector hooks like `alpha_mv.smp_callin`, generic Linux CPU hotplug/startup, and mm-context/TLB helpers.
- Risks/study notes: secondary startup is timeout-heavy and SRM-console-mediated; `smp_secondary_alive` is a simple handshake variable, so ordering barriers matter; interrupt/TLB logic assumes Alpha ASN semantics; firmware messaging (`txrdy/rxrdy`, `ipc_buffer`) is very platform-specific and brittle.
