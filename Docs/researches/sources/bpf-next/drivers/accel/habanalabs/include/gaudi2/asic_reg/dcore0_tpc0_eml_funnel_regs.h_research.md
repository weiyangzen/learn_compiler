# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_funnel_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_funnel_regs.h`
- Purpose: CoreSight funnel register map that multiplexes trace inputs into a single output.
- Important symbols: `CTRL_REG`, `PRIORITY_CTRL_REG`, integration ATB registers, `ITCTRL`, claim/lock/auth registers, and ID registers.
- Dependencies/integration: sits between trace producers and sinks such as ETF; priority and enable settings determine which trace stream is forwarded under contention.
- Risks/study notes: programming is sensitive to lock state and can silently fail if the funnel remains locked; only addresses are present, so field semantics must come from external docs.
