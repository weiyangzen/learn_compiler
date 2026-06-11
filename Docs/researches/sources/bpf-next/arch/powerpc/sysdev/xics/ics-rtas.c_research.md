# Research: sources/bpf-next/arch/powerpc/sysdev/xics/ics-rtas.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/xics/ics-rtas.c`
- Purpose: RTAS-managed ICS backend for XICS.
- Key symbols/config: RTAS tokens `ibm_get_xive`, `ibm_set_xive`, `ibm_int_on`, `ibm_int_off`; irq chip hooks for startup/mask/unmask/affinity; and singleton `ics_rtas`.
- Dependencies/integration/risks: depends on RTAS services being present and on common XICS server routing; host matching deliberately excludes only legacy `"chrp,iic"` parents, so this backend claims most non-8259 OF interrupts.
