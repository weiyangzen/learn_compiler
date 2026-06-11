# Research: sources/bpf-next/arch/arm/include/asm/spectre.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/spectre.h`
Purpose: ARM Spectre/BHB mitigation state enums and hooks. Key symbols/config: vulnerability state enums, method bitmasks (`BPIALL`, `ICIALLU`, `SMC`, `HVC`, `LOOP8`), `spectre_v2_update_state()`, `spectre_bhb_update_vectors()`, and CPU-specific bug-init helpers. Dependencies/integration: ties into generic CPU vulnerability reporting and vector patching. Risks/study notes: method bitmasks are combinable; vector update suggests runtime patching of exception vectors.
