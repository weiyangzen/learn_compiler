# Research: sources/bpf-next/include/linux/hypervisor.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/hypervisor.h`
Purpose: small generic hypervisor helper layer, mainly for pinning vCPUs and detecting isolated PCI-function environments. Important symbols: `hypervisor_pin_vcpu()`, `jailhouse_paravirt()` on non-x86, and `hypervisor_isolated_pci_functions()`. Dependencies/integration: x86 path delegates to `x86_platform.hyper`, non-x86 path uses OF compatibility checks; used by generic code wanting a lightweight hypervisor capability query without including arch internals. Risks/study notes: header guard macro is misspelled `_HYPEVISOR_H`, but consistently so within the file; `hypervisor_isolated_pci_functions()` bakes policy for `S390`, `LOONGARCH`, and Jailhouse only.
