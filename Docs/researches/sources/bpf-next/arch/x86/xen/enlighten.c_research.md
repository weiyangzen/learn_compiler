# Research: sources/bpf-next/arch/x86/xen/enlighten.c

Source group: `group-000955-3f019cfa9839`
Grouped report: `Docs/researches/groups/group-000955-3f019cfa9839_research.md`

## `sources/bpf-next/arch/x86/xen/enlighten.c`
- Purpose: common Xen guest plumbing shared by PV/HVM/PVH paths: hypercall dispatch selection, VCPU-info registration/restore, panic/reboot handling, extra-memory accounting, and some early global state.
- Important symbols: static call `xen_hypercall`, per-CPU `xen_vcpu`/`xen_vcpu_info`/`xen_vcpu_id`, `xen_domain_type`, `HYPERVISOR_shared_info`, `xen_cpuhp_setup()`, `xen_vcpu_setup()`, `xen_vcpu_restore()`, `xen_reboot()`, `xen_pin_vcpu()`.
- Dependencies/integration: integrates with CPU hotplug, Xen VCPU/platform/sched ops, boot-time vendor detection, panic notifier chain, runstate/timer setup, and balloon/unpopulated-page paths.
- Behavior highlights: dynamically selects the correct hypercall thunk for AMD/HYGON vs Intel; registers per-VCPU shared info exactly once; rebuilds that state on restore; exposes Xen reboot/crash semantics; and tracks “extra memory” regions for later balloon/unpopulated-page use.
- Risks: `xen_vcpu_setup()` panics on failed registration and cannot be retried for an already registered VCPU; restore paths temporarily down/up other VCPUs and assume Xen support; `xen_pin_vcpu()` permanently disables further attempts after certain hypervisor errors.
- Study notes: this file is the best top-level map of Xen guest-global state, especially `xen_domain_type`, `xen_start_flags`, and the split between shared-info pointers and per-CPU registered `vcpu_info`.
