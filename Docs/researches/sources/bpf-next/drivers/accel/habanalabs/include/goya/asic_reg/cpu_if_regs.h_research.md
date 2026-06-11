# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/cpu_if_regs.h

Source group: `group-001007-e7fbd4886a09`
Grouped report: `Docs/researches/groups/group-001007-e7fbd4886a09_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/cpu_if_regs.h`
- Purpose: auto-generated MMIO addresses for the Goya `CPU_IF` block.
- Important symbols: register names cover AXI `ARUSER/AWUSER` overrides and enable bits, cache/lock/protection override registers, max outstanding transactions, early BRESP, forced OK responses, CPU upper address bits, and AXI split interrupt state.
- Integration role: this block looks like the CPU-facing AXI bridge/interface configuration surface; low-level software can tune transaction attributes and observe interface faults.
- Dependencies: mask definitions are not shown in this prompt, so consumers likely pair these addresses with another generated mask header.
- Risks: override registers are easy to misuse because they can globally change transaction semantics; lack of local masks in this subset means readers need companion files before manipulating fields safely.
- Study notes: this header is small but important for tracing CPU-to-fabric behavior and workaround plumbing.
