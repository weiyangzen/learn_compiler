# Research: sources/bpf-next/arch/powerpc/sysdev/xics/ics-native.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/xics/ics-native.c`
- Purpose: native MMIO ICS backend that programs XIVE entries for source interrupt routing and masking.
- Key symbols/config: `struct ics_native`, `ics_native_xive()`, unmask/mask/startup/affinity hooks, `interrupt-ranges` parsing, and `xics_register_ics()` via `ics_native_add_one()`.
- Dependencies/integration/risks: depends on OF MMIO mapping and common XICS server-selection logic; if multiple interrupt ranges are present, the code warns and only supports one.
