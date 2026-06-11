# Research: sources/bpf-next/arch/powerpc/sysdev/xics/xics-common.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/xics/xics-common.c`
- Purpose: shared XICS orchestration layer that picks ICP/ICS backends, owns the XICS irqdomain, manages CPPR/server state, sets up IPIs, and handles CPU setup/teardown/migration.
- Key symbols/config: globals `icp_ops`, `xics_host`, `xics_default_server`, `xics_ics`; `xics_init()`, `xics_register_ics()`, host-domain map/xlate, `xics_get_irq_server()`, `xics_setup_cpu()`, and hotplug helpers.
- Dependencies/integration/risks: this is the central glue between backend-specific ICP/ICS code and generic IRQ core; visible limitations include single-ICS registration, a reduced affinity model (“all CPUs” or effectively one CPU), and hotplug migration logic that scans every IRQ descriptor.
