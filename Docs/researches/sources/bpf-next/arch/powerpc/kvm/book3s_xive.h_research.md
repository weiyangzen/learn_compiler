# Research: sources/bpf-next/arch/powerpc/kvm/book3s_xive.h

Source group: `group-000831-b5a6abc8434c`
Grouped report: `Docs/researches/groups/group-000831-b5a6abc8434c_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_xive.h`
- Purpose: shared type/layout header for XIVE-backed interrupt virtualization, covering per-source state, per-vCPU queue/presenter state, and helper APIs used by both XICS-on-XIVE and XIVE-native devices.
- Important symbols: `struct kvmppc_xive_irq_state` adds XIVE-specific fields (`ipi_number`, passthrough IRQ data, `old_p/old_q`, `eisn`, migration scratch); `struct kvmppc_xive_vcpu` stores queue state, escalation IRQs, and CPPR/MFRR emulation; `struct kvmppc_xive` is the VM device root.
- Helper logic: `kvmppc_xive_select_irq()` switches between emulated IPI and passthrough IRQ backing; `kvmppc_xive_find_source()` maps guest IRQ to source block; `xive_prio_from_guest()` compresses guest priorities into supported XIVE queue priorities.
- Integration role: this header bridges XICS compatibility code and XIVE native code, and reuses XICS constants by including `book3s_xics.h`.
- Dependencies/configuration: gated by `CONFIG_KVM_XICS`; depends on XIVE kernel types like `struct xive_irq_data` and `struct xive_q`, plus KVM arch fields for vCPU state.
- Risks: queue count is fixed at 8 and guest priorities above 6 are collapsed, so callers must preserve the guest-visible mapping separately; `__xive_read_eq()` is a low-level queue primitive and any toggle/index misuse will corrupt interrupt consumption.
- Study notes: this header is effectively the contract between hardware-facing XIVE code and guest-facing KVM code. Track `guest_priority` versus `act_priority`, and `cppr` versus `hw_cppr`, because most later transitions are about reconciling those pairs.
