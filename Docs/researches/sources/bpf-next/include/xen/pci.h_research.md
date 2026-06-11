# Research: sources/bpf-next/include/xen/pci.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/pci.h`
- Purpose: Linux Xen PCI ownership/reset helper declarations with dom0-only real implementations.
- Important symbols: `xen_reset_device`, `xen_find_device_domain_owner`, `xen_register_device_domain_owner`, `xen_unregister_device_domain_owner`.
- Dependencies/integration: gated by `CONFIG_XEN_DOM0`; non-dom0 builds get static inline stubs returning `-1`.
- Risks: callers must handle stubbed failure behavior on non-dom0 configs. Return-value contract is minimal in this header.
- Study notes: small capability surface; actual behavior lives elsewhere.
