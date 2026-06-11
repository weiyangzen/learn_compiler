# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_spmu_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_spmu_regs.h`
- Purpose: system PMU/performance-monitor unit register map for TPC0 EML instrumentation.
- Important symbols: event counters `PMEVCNTR0..5`, cycle counter low/high, event-type selectors `PMEVTYPER0..5`, status/overflow registers, enable/interrupt-set-clear registers, `PMCR_EL0`, and standard PMU lock/ID registers.
- Dependencies/integration: software profiling stacks can configure event types, enable counters, sample overflow, and correlate with trace infrastructure.
- Risks/study notes: 64-bit counters are split low/high; overflow and status registers usually require careful read/clear ordering; event-number meanings are not encoded here.
