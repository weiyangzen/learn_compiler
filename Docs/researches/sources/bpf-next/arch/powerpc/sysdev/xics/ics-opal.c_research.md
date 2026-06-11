# Research: sources/bpf-next/arch/powerpc/sysdev/xics/ics-opal.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/xics/ics-opal.c`
- Purpose: OPAL-managed ICS backend.
- Key symbols/config: `opal_get_xive()/opal_set_xive()` wrappers, server mangling/unmangling helpers, `ics_opal_irq_chip`, and singleton `ics_hal`.
- Dependencies/integration/risks: depends on OPAL firmware, common XICS affinity selection, and the currently trivial “link bits” server encoding; `host_match()` always returns true, so this backend is intentionally global.
