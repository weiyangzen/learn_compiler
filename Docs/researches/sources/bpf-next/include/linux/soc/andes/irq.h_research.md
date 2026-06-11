# Research: sources/bpf-next/include/linux/soc/andes/irq.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/andes/irq.h`
- Purpose: Andes SoC/CPU interrupt and CSR constant definitions.
- Important symbols: PMU IRQ number `ANDES_RV_IRQ_PMOVI`, SLI cause base, and CSR addresses `ANDES_CSR_SLIE`, `SLIP`, `SCOUNTEROF`.
- Dependencies/integration: meant for RISC-V Andes interrupt/PMU support code.
- Risks/study notes: header is constants-only; correctness depends entirely on matching privileged-architecture/SoC definitions.
