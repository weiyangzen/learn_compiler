# Research: sources/bpf-next/arch/x86/kernel/cpu/hypervisor.c

Source group: `group-000925-303a7acfca65`
Grouped report: `Docs/researches/groups/group-000925-303a7acfca65_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/hypervisor.c`
- Purpose: common hypervisor detection and platform hook installation for x86 guests.
- Important symbols: static `hypervisors[]` priority-ordered table, `detect_hypervisor_vendor()`, `copy_array()`, `init_hypervisor_platform()`, exported `x86_hyper_type`, and boot param `nopv`.
- Dependencies/config: compile-time inclusion depends on `CONFIG_XEN_PV`, `CONFIG_XEN_PVHVM`, `CONFIG_KVM_GUEST`, `CONFIG_JAILHOUSE_GUEST`, `CONFIG_ACRN_GUEST`, `CONFIG_BHYVE_GUEST`; runtime depends on each backend’s `detect()` callback and `struct hypervisor_x86` layout.
- Integration role: selects one hypervisor implementation, copies its init/runtime method tables into global `x86_init.hyper` and `x86_platform.hyper`, then runs `x86_init.hyper.init_platform()`.
- Risks/study notes: selection is by highest reported priority, so overlapping detectors must coordinate carefully; `nopv` suppresses paravirt-capable entries unless they explicitly opt out via `ignore_nopv`.
