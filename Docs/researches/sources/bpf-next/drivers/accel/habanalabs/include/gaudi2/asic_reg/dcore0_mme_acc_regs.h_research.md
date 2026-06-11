# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_acc_regs.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_acc_regs.h`
Small register map for `DCORE0_MME_ACC` (`ACC`). Purpose appears to be MME writeback/AXI accumulator-side control: WBC AXI/rate-limit settings, stall/cache/prot controls, AP LFSR seed/polynomial registers, backpressure and clock gating, inflight counters, E2E credits, interrupt cause/mask/clear, aggregation counters, BIST, and write-aggregation status. No masks are provided here, so visible information is limited to block structure and naming. Integration role is a localized control/diagnostic block around MME writeback/accumulation behavior. Risks are moderate: several low-level timing/test knobs (`LFSR`, `CLK_GATE_EN`, `BIST`) are exposed directly, so misuse could affect datapath observability or behavior.
