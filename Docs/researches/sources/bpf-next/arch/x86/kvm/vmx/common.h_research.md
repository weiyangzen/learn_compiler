# Research: sources/bpf-next/arch/x86/kvm/vmx/common.h

Source group: `group-000941-6649d61b8488`
Grouped report: `Docs/researches/groups/group-000941-6649d61b8488_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/common.h`
Purpose: shared VMX/VT low-level definitions used by both classic VMX and TDX-adjacent VT paths, especially exit-reason decoding, posted interrupt delivery, and EPT-violation fault translation.

Important symbols/configuration:
- `union vmx_exit_reason`: bitfield view over the 32-bit VM-exit reason, including `basic`, `bus_lock_detected`, `enclave_mode`, `failed_vmentry`.
- `struct vcpu_vt`: common VT per-vCPU state, including posted interrupt descriptor `pi_desc`, wakeup list, cached exit information, `guest_state_loaded`, `emulation_required`, and `msr_host_kernel_gs_base` on x86_64.
- `is_td()` / `is_td_vcpu()`: compile-time-gated helpers for distinguishing TDX VMs/vCPUs.
- `vt_is_tdx_private_gpa()`: treats non-direct GPA as TDX-private.
- `__vmx_handle_ept_violation()`: converts EPT violation qualification bits into KVM page-fault error flags and injects via `kvm_mmu_page_fault()`.
- `kvm_vcpu_trigger_posted_interrupt()` and `__vmx_deliver_posted_interrupt()`: PIR posting plus wakeup/IPI notification path.

Dependencies:
- `<linux/kvm_host.h>`, `<asm/posted_intr.h>`, local `"mmu.h"`.
- Uses KVM MMU fault flags, posted-interrupt helpers, SMP conditionals, and TDX VM type constants under `CONFIG_KVM_INTEL_TDX`.

Integration role:
- Bridges raw VMX exit/interrupt mechanisms into KVM’s architecture-neutral MMU and vCPU scheduling paths.
- Shared VT layer lets `main.c` dispatch both VMX and TDX through common structures and some common helpers.

Risks:
- `union vmx_exit_reason` bitfield layout is compiler/ABI-sensitive in principle; correctness assumes kernel-supported layout semantics.
- Posted interrupt logic depends on ordering guarantees around `vcpu->mode` and `PID.ON`; subtle races are explicitly handled with memory-barrier assumptions.
- EPT violation translation must preserve read/write/fetch/present/final-vs-page semantics precisely or guest fault behavior diverges.

Study notes:
- The comment blocks in posted-interrupt helpers are worth reading closely; they explain why spurious notification IPIs are acceptable.
- For TDX, private/shared GPA classification is inverted relative to “direct map” intuition; this helper encodes that rule.
