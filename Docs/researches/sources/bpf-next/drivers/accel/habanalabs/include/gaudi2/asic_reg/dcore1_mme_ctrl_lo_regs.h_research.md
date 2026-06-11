# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore1_mme_ctrl_lo_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore1_mme_ctrl_lo_regs.h`
- Purpose: low-level control register map for the DCORE1 MME controller.
- Important symbols: architectural status/command, sync-object address/value pairs, stream-select registers (`ARCH_A_SS`, `ARCH_B_SS`, `ARCH_COUT_SS`), QM stall/logging, EUS rollup controls, PCU rate-limit controls and dummy-data injection, protection/AGU/QM config, interrupts, EU rate-limit config, and debug words.
- Dependencies/integration: this is the local MMIO control plane for one matrix-math engine instance; it coordinates command execution, synchronization, and datapath throttling around the MME.
- Risks/study notes: command, interrupt-clear, and rate-limit registers are likely side-effectful; the presence of dummy-data and debug registers suggests bring-up/test hooks that production code should isolate carefully.
