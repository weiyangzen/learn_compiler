# Research: sources/bpf-next/include/linux/qed/qed_iov_if.h

Source group: `group-003804-a078b0bd23d5`
Grouped report: `Docs/researches/groups/group-003804-a078b0bd23d5_research.md`

## `sources/bpf-next/include/linux/qed/qed_iov_if.h`
Small SR-IOV control interface exposing PF-to-VF management operations through `struct qed_iov_hv_ops`. Important symbols are the method pointers for VF configuration, MAC/VLAN/link state, spoof checking, rate limiting, and trust. Dependency is only `qed_if.h` plus Linux `ifla_vf_info` through that include chain. Integration role is straightforward: a hypervisor/PF management API surface; risk is semantic rather than structural, since VF identifiers and policy expectations must stay consistent with the core driver.
