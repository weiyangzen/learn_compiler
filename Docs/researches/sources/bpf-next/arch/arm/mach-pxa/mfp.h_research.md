# Research: sources/bpf-next/arch/arm/mach-pxa/mfp.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/mfp.h`
Purpose: compatibility wrapper exposing the generic PXA MFP API under the mach-pxa include path. Key symbols/config: only includes `<linux/soc/pxa/mfp.h>`. Dependencies/integration: lets older mach-pxa code include a local header while using the common subsystem definition. Risks/study notes: no logic here; it exists to stabilize include paths.
