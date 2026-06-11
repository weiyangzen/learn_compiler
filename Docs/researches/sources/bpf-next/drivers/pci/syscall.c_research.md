# Research: sources/bpf-next/drivers/pci/syscall.c

Source group: `group-002964-3ab0c1be9f54`
Grouped report: `Docs/researches/groups/group-002964-3ab0c1be9f54_research.md`

## `sources/bpf-next/drivers/pci/syscall.c`
- Purpose: legacy syscalls for direct PCI config-space read/write from userspace.
- Important symbols:
  - `SYSCALL_DEFINE5(pciconfig_read, ...)`
  - `SYSCALL_DEFINE5(pciconfig_write, ...)`
- Dependencies: PCI config read/write helpers (`pci_user_*`), capability checks, lockdown policy (`security_locked_down(LOCKDOWN_PCI_ACCESS)`), and `pci_get_domain_bus_and_slot()` lookup.
- Integration role: architecture-generic syscall entry points for privileged raw PCI config access on domain 0.
- Risks:
  - Writes are blocked by both `CAP_SYS_ADMIN` and lockdown; reads require `CAP_SYS_ADMIN`.
  - Read syscall writes `0xff/0xffff/0xffffffff` on failure for compatibility with old userspace that ignores return codes.
  - Interface is domain-0-only in this implementation.
- Study notes: very small wrapper layer; interesting mainly for ABI quirks and security gating.
