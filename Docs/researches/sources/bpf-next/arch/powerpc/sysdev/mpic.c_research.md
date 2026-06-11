# Research: sources/bpf-next/arch/powerpc/sysdev/mpic.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/mpic.c`
- Purpose: core OpenPIC/MPIC driver for multiple PowerPC platforms, covering MMIO/DCR access, source/IPI/timer programming, irqdomain integration, SMP IPIs, affinity, platform quirks, suspend/resume, and optional HT/MSI/Freescale error-interrupt support.
- Key symbols/config: register-access layer (`_mpic_read/_write` and wrappers), `mpic_alloc()/mpic_init()`, host-domain map/xlate, irq chips for normal/IPI/timer/HT cases, source vector/destination helpers, HT fixup scans, FSL version/error-int handling, and CPU bringup/teardown paths.
- Dependencies/integration/risks: this is a high-complexity hub depending on OF, PCI/MSI, SMP, PM, KVM/HT quirks, and helper hooks from `mpic.h`; visible risks include global singleton state (`mpic_primary`), compile-time feature maze, busy-wait loops on mask/unmask, and a noted allocation/mapping leak path when irq-domain creation fails.
