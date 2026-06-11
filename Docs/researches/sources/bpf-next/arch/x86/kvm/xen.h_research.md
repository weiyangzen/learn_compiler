# Research: sources/bpf-next/arch/x86/kvm/xen.h

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/kvm/xen.h`
Public/internal Xen-KVM header that declares Xen emulation entry points and exposes inline feature gates around the deferred static key `kvm_xen_enabled`. Important helpers are `kvm_xen_sw_enable_lapic()`, `kvm_xen_msr_enabled()`, `kvm_xen_is_hypercall_page_msr()`, `kvm_xen_hypercall_enabled()`, pending-interrupt/timer queries, and runstate wrappers like `kvm_xen_runstate_set_running()`. It also defines 32-bit compatibility ABI structs (`compat_vcpu_info`, `compat_shared_info`, `compat_vcpu_runstate_info`, `compat_sched_poll`) used directly by `xen.c`. Study notes: this file is the contract layer between generic x86 KVM code and optional `CONFIG_KVM_XEN`; the stubbed `#else` section matters because callers may compile unconditionally against these helpers.
