# Research: sources/bpf-next/arch/powerpc/sysdev/xics/icp-native.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/xics/icp-native.c`
- Purpose: native MMIO ICP backend for XICS, with KVM latch integration and per-CPU interrupt-presentation mappings.
- Key symbols/config: `struct icp_ipl`, `icp_native_regs[NR_CPUS]`, MMIO xirr/qirr helpers, `icp_native_get_irq()`, IPI handling, offline-CPU flush helpers, and DT-driven `ibm,interrupt-server-ranges` mapping.
- Dependencies/integration/risks: depends on OF MMIO resources, KVM PPC helpers, and CPU-present/hard-ID mapping; comments explicitly note the hard-CPU-ID == interrupt-server-ID assumption is theoretically broken.
