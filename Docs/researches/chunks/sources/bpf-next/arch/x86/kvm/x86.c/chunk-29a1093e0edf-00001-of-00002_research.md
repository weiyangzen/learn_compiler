## `sources/bpf-next/arch/x86/kvm/x86.c` (chunk 1)

**Purpose**  
This chunk is the core x86 KVM control layer that sits above vendor backends (`kvm_x86_ops`) and below user ABI/ioctl handling. It initializes x86-wide capability state, mediates control-register/MSR behavior, manages pvclock/TSC virtualization, handles exceptions and emulation, and exposes much of the x86-specific VM/VCPU ioctl surface.

**Important symbols and configuration**
- Global capability/state objects: `kvm_caps`, `kvm_host`, `kvm_x86_ops`.
- Vendor dispatch is heavily abstracted through static-call wrappers generated from `asm/kvm-x86-ops.h`; most arch actions eventually route through `kvm_x86_call(...)`.
- Module parameters materially change behavior:
  - MSR policy: `ignore_msrs`, `report_ignored_msrs`
  - timing/TSC: `min_timer_period_us`, `tsc_tolerance_ppm`, `pi_inject_timer`
  - feature toggles: `enable_vmware_backdoor`, `enable_pmu`, `enable_mediated_pmu`, `eager_page_split`, `mitigate_smt_rsb`, `enable_apicv`, `enable_ipiv`, `enable_device_posted_irqs`, `allow_smaller_maxphyaddr`
  - forced emulation: `force_emulation_prefix`
- Feature gating is split by config macros, especially `CONFIG_X86_64`, `CONFIG_KVM_HYPERV`, `CONFIG_KVM_XEN`, `CONFIG_KVM_SMM`, `CONFIG_KVM_IOAPIC`, `CONFIG_X86_SGX_KVM`, `CONFIG_KVM_COMPAT`, `CONFIG_HAVE_KVM_PM_NOTIFIER`.
- ABI-visible stats tables: `kvm_vm_stats_desc/header`, `kvm_vcpu_stats_desc/header`.
- Large MSR inventories drive ABI exposure and filtering:
  - `msrs_to_save*`
  - `emulated_msrs_all`
  - `msr_based_features*`

**Key subsystems visible in this chunk**
- **MSR framework**
  - `kvm_do_msr_access()` centralizes ignored/unsupported MSR behavior.
  - `kvm_set_msr_common()` / `kvm_get_msr_common()` are the main software MSR switchboards.
  - Host/userspace policy is explicit via `host_initiated` and `kvm_msr_allowed()`.
  - Special handling exists for CET/SSP/XFD/XSS/TSC/APIC/Hyper-V/Xen/MCE/pvclock/PMU MSRs.
- **Exception/event injection**
  - `kvm_multiple_exception()`, `kvm_queue_exception*()`, `kvm_requeue_exception()`, `kvm_inject_page_fault()`.
  - Double-fault/triple-fault synthesis is explicit and nested virtualization aware.
  - Exception payload support is wired into the VCPU events ABI.
- **Control-register and xstate management**
  - `kvm_set_cr0/cr3/cr4/cr8()`, `load_pdptrs()`, `__kvm_set_xcr()`.
  - Post-write hooks (`kvm_post_set_cr0/cr4`) trigger MMU context resets or guest TLB flush requests.
- **TSC and pvclock**
  - `kvm_set_tsc_khz()`, `kvm_synchronize_tsc()`, `kvm_vcpu_write_tsc_offset()`, `kvm_guest_time_update()`, `get_kvmclock_ns()`.
  - The code tracks matched-TSC generations across vCPUs and conditionally enables masterclock behavior.
  - Wallclock and system-time MSRs feed KVM paravirtual clock pages.
- **Emulation/MMIO/PIO**
  - `x86_emulate_instruction()` is the core emulation driver in this chunk.
  - `emulate_ops` wires KVM helpers into the generic x86 emulator.
  - MMIO/PIO are split between in-kernel handling and userspace exits via fragment/state caching.
- **ioctl / ABI plumbing**
  - `kvm_arch_dev_ioctl()`, `kvm_arch_vcpu_ioctl()`, `kvm_arch_vm_ioctl()`, compat handler, device-attr helpers.
  - This chunk exposes LAPIC/MSR/CPUID/XSAVE/XCRS/TSC/nested-state/MCE/debugregs/vCPU events/clock/filter capabilities.
- **MSR filtering**
  - `kvm_vm_ioctl_set_msr_filter()` installs an SRCU/RCU-managed filter bitmap and forces intercept recalculation.

**Dependencies and integration role**
- Tight dependencies on local KVM x86 components: `mmu.h`, `lapic.h`, `ioapic.h`, `pmu.h`, `hyperv.h`, `xen.h`, `smm.h`, `cpuid.h`, `kvm_emulate.h`.
- Uses generic kernel infrastructure extensively: SRCU, notifier paths, per-CPU storage, tracepoints, perf, pvclock/timekeeper, memslots, uaccess, module params.
- Integrates both hardware backends and userspace ABI:
  - backend via `kvm_x86_ops`
  - userspace via `KVM_*` ioctls and `struct kvm_run` exits
  - in-kernel devices via LAPIC/PIC/IOAPIC/MMIO/PIO buses

**Risks / subtle areas**
- MSR behavior is intentionally nuanced; `ignore_msrs` can hide guest-visible failures and alter migration/debug semantics.
- TSC/pvclock code is concurrency-sensitive and relies on seqcounts, raw spinlocks, per-CPU TSC knowledge, and host clocksource properties.
- Control-register writes can invalidate MMU roots or require precise TLB semantics; mistakes here cause hard-to-debug guest corruption.
- Exception state handling mixes pending/injected/vmexit payload cases and contains compatibility quirks for old userspace.
- XSTATE-managed MSRs require guest FPU state to be resident before access; paths around `kvm_load_guest_fpu()` / `kvm_put_guest_fpu()` are easy to misuse.
- MMIO emulation deliberately falls back to userspace ABI behavior even for some host-memory failures; correctness follows KVM ABI, not always architectural purity.
- This chunk ends in the middle of `x86_emulate_instruction()`, so final completion/writeback paths are not visible here.

**Study notes**
- Read this file as the x86 KVM “policy and orchestration” layer, not the hardware backend.
- Good anchor functions for understanding control flow:
  - `kvm_set_msr_common()`
  - `kvm_get_msr_common()`
  - `kvm_set_cr0()/cr3()/cr4()`
  - `kvm_guest_time_update()`
  - `kvm_arch_vcpu_ioctl()`
  - `x86_emulate_instruction()`
- The dominant pattern is: validate architectural rules locally, then hand execution to backend ops or userspace exit machinery.
- Since this is only chunk 1 of 2, any conclusions about full emulation completion, run-loop behavior, or teardown/init paths should be deferred until the second chunk is reviewed.
