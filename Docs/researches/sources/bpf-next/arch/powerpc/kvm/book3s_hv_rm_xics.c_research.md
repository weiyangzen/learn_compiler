# Research: sources/bpf-next/arch/powerpc/kvm/book3s_hv_rm_xics.c

Source group: `group-000829-6baefab7be3b`
Grouped report: `Docs/researches/groups/group-000829-6baefab7be3b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_rm_xics.c`
- Purpose: real-mode XICS interrupt controller emulation, including ICP/ICS delivery state machines, resend/reject handling, passthrough interrupt completion, and host-core IPI redirection for waking unloaded VCPUs.
- Important symbols/configuration: tunables `h_ipi_redirect` and `kvm_irq_bypass`; `icp_rm_deliver_irq()` is the central delivery/retry engine; `xics_rm_h_xirr/h_ipi/h_cppr/h_eoi` implement major hypercalls in real mode; `kvmppc_deliver_irq_passthru()` handles direct MSI passthrough delivery and EOI.
- Dependencies: XICS structures (`kvmppc_xics`, `icp`, `ics_irq_state`), `local_paca`, host real-mode ops (`kvmppc_host_rm_ops_hv`), OPAL/XIVE interrupt plumbing, and KVM pending-exception bits.
- Integration role: keeps interrupt delivery in real mode when possible, only escalating to host mode when debug/EOI notifier/rm_action paths require it. It also mediates waking VCPUs not currently resident on a physical core.
- Risks: the ICP state machine relies on atomic 64-bit state transitions plus careful resend-map ordering. Lost wakeups, duplicate rejects, or stale `rm_action` state would directly break interrupt delivery. Passthrough paths also adjust host IRQ affinity dynamically.
- Study notes: understand the split between ICP state transitions (`cppr`, `mfrr`, `xisr`, `pending_pri`) and ICS per-source state (`priority`, `pq_state`, `resend`). The comments are unusually detailed and worth following closely.
