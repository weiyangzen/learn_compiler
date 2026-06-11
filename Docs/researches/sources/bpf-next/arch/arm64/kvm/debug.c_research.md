# Research: sources/bpf-next/arch/arm64/kvm/debug.c

Source group: `group-000735-3087f17ddfb8`
Grouped report: `Docs/researches/groups/group-000735-3087f17ddfb8_research.md`

## `sources/bpf-next/arch/arm64/kvm/debug.c`
- Purpose: arm64 KVM debug/perf/trace control path. It programs `MDCR_EL2`, tracks ownership of debug resources, supports userspace guest debugging, and manages host tracing state relevant to guest entry.
- Important symbols/config:
  - `kvm_arm_setup_mdcr_el2()` builds the per-vCPU `MDCR_EL2` value to trap PMU, debug, SPE/TRBE/TRF, and optionally route guest debug exceptions to EL2.
  - `kvm_init_host_debug_data()` snapshots host capabilities into per-CPU host data: PMU counters, breakpoint/watchpoint counts, SPE/BRBE/TRBE availability.
  - `setup_external_mdscr()` builds the guest-facing `MDSCR_EL1` when KVM/host owns debug state.
  - `kvm_vcpu_load_debug()` / `kvm_vcpu_put_debug()` decide between `VCPU_DEBUG_HOST_OWNED`, `VCPU_DEBUG_GUEST_OWNED`, and `VCPU_DEBUG_FREE`, and handle single-step state borrowing/restoration.
  - `kvm_debug_set_guest_ownership()` switches ownership after trapped guest debug-reg access.
  - `kvm_debug_handle_oslar()` emulates OS Lock effects by rewriting `OSLSR_EL1` and reloading the vCPU context.
  - `kvm_enable_trbe()`, `kvm_disable_trbe()`, `kvm_tracing_set_el1_configuration()` export host tracing controls that KVM honors during guest execution.
- Dependencies:
  - Uses `host_data_ptr()` per-CPU shared structures, `pmcr_el0`, debug feature ID fields, trace/profiler sysregs, and VHE vs nVHE distinctions.
  - Protected KVM disables some tracing behavior outright.
- Integration role:
  - Supplies the debug/tracing portion of vCPU load/put, complementing timer/VGIC/PMU load-save in `arm.c`.
  - Ensures guest-visible debug behavior remains coherent when userspace is debugging the guest or when host ownership must override guest ownership.
- Risks:
  - Single-step handling mutates guest CPSR state and maintains pending host/guest step flags; ordering mistakes here would be hard to diagnose.
  - Ownership transitions are stateful and interact with trap configuration in `MDCR_EL2`.
  - TRBE/trace helpers depend on preemption state, mode (VHE/nVHE), protected KVM, and host-side register programming.
- Study notes:
  - `MDCR_EL2` is the main policy register in this file.
  - The ownership model is the key abstraction: once you know who owns debug regs, the rest of the load/put behavior is easier to follow.
