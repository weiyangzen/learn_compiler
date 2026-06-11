# Research: sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_if_common.c

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_if_common.c`
Core Speed Select userspace interface: registers `/dev/isst_interface`, multiplexes IOCTL families, caches CPU/package/PUnit mapping, validates mailbox/MSR operations, and persists set operations in a hash for resume replay. Important symbols are `punit_callbacks[]`, `isst_store_cmd()`, `isst_if_exec_multi_cmd()`, `isst_if_get_pci_dev()`, CPU hotplug setup, and command whitelists; dependencies are `uapi/linux/isst_if.h`, MSRs, PCI topology, and backend callback registration from the mailbox/MMIO/TPMI drivers. Risks/study notes: this file owns a lot of mutable global state, PCI-device caching is lifetime-sensitive, and correctness depends on whitelist tables staying aligned with hardware-supported commands.
