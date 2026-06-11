# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/xen_shinfo_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/xen_shinfo_test.c`
Purpose: very broad Xen HVM integration test for shared-info mapping, vcpu_info, pvclock, runstate, event channels, timers, poll hypercalls, memslot slow paths, eventfd routing, and shinfo locking races. Important symbols: Xen GPA/GVA layout constants, many sync op enums, guest-side `evtchn_handler()` and `guest_code()`, host-side attribute setup via `KVM_XEN_HVM_{CONFIG,SET_ATTR,GET_ATTR}` and `KVM_XEN_VCPU_{SET_ATTR,GET_ATTR}`, plus `juggle_shinfo_state()` race thread. Dependencies/integration: requires `KVM_CAP_XEN_HVM` feature bits, eventfd/irq routing, Xen hypercall interception through a configured MSR, and direct shared-page remapping tests. Risks/study notes: this is one of the richest ABI exercisers in the set; it intentionally tests both fast and slow paths, 32-bit/64-bit runstate layouts across page boundaries, timer loss during invalid-shinfo windows, and attribute behavior when backed by GFN vs HVA.
