# Research: sources/bpf-next/arch/x86/kernel/amd_node.c

Source group: `group-000921-b97e6d183cc2`
Grouped report: `Docs/researches/groups/group-000921-b97e6d183cc2_research.md`

## `sources/bpf-next/arch/x86/kernel/amd_node.c`
- Purpose: AMD Zen-era node and SMN/HSMP access support, including exclusive PCI-config reservation and optional debugfs accessors.
- Important symbols/config: `amd_node_get_func()`, `amd_smn_read()`, `amd_smn_write()`, `amd_smn_hsmp_rdwr()`; internal `amd_roots`, `smn_mutex`, `smn_exclusive`; boot option `amd_smn_debugfs_enable`.
- Dependencies: PCI root-host enumeration, exclusive config-space reservation (`pci_request_config_region_exclusive`), debugfs, `amd_num_nodes()`, Zen CPU feature detection.
- Integration role: maps logical AMD nodes to root devices and exposes the common SMN transport used by AMD platform code.
- Risks: SMN accesses have weak error detectability by design; code assumes roots can be evenly partitioned across nodes; enabling debugfs allows raw register access and taints the kernel on writes.
- Study notes: initialization is gated on `X86_FEATURE_ZEN`; the core abstraction is `__amd_smn_rw()`, which multiplexes between normal SMN and HSMP index/data register pairs.
