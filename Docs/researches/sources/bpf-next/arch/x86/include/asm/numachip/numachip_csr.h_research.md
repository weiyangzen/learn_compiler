# Research: sources/bpf-next/arch/x86/include/asm/numachip/numachip_csr.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/numachip/numachip_csr.h`
- Purpose: Numascale NumaChip CSR address/layout helpers for both original and NumaChip2 hardware.
- Key symbols/config: CSR node/offset macros, local CSR base/range constants, `lcsr_address`, `read_lcsr`, `write_lcsr`, NumaChip2 bases and timer/APIC offsets, `numachip2_{read,write}{32,64}_lcsr`, `numachip2_timer()`.
- Dependencies/integration: uses direct virtual mapping (`__va`) and MMIO accessors; intended for platform-specific interrupt/timer/CSR programming.
- Risks: endian-swapping on legacy `read_lcsr/write_lcsr` is explicit; wrong offset/node composition would hit wrong hardware state. Direct `__va` assumes fixed mapping.
- Study notes: note the distinction between older global/local CSR addressing and the simpler fixed-under-4G NumaChip2 layout.
