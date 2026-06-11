# Research: sources/bpf-next/drivers/misc/vmw_vmci/Kconfig

Source group: `group-002311-34176466022f`
Grouped report: `Docs/researches/groups/group-002311-34176466022f_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/Kconfig`
- Purpose: Kconfig entry for the VMware VMCI virtual device driver.
- Important configuration: `config VMWARE_VMCI` is tristate, depends on `(X86 || ARM64) && !CPU_BIG_ENDIAN && PCI`, and documents module name `vmw_vmci`.
- Integration role: enables the VMCI transport used elsewhere in VMware guest features, including the balloon driver’s optional doorbell wakeups.
- Study notes: the dependency set highlights the ABI assumptions: PCI transport plus little-endian x86/arm64 guests only.
