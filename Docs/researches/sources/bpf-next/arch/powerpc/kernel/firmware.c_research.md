# Research: sources/bpf-next/arch/powerpc/kernel/firmware.c

Source group: `group-000820-3e1ef571f66d`
Grouped report: `Docs/researches/groups/group-000820-3e1ef571f66d_research.md`

## `sources/bpf-next/arch/powerpc/kernel/firmware.c`
Purpose: minimal firmware feature/bootstrap state, mainly exporting `powerpc_firmware_features` on `CONFIG_PPC64` and detecting KVM guest execution. Important symbols are `powerpc_firmware_features`, static key `kvm_guest`, and `check_kvm_guest()`, which probes `/hypervisor` in the device tree for `"linux,kvm"` and enables the branch key at `core_initcall` time. Integration is intentionally small and DT-driven; risk is low, but callers depend on this running before later guest-specific init (`// before kvm_guest_init()`), so ordering is the main study point.
