# Research: sources/bpf-next/drivers/hwspinlock/sun6i_hwspinlock.c

Source group: `group-001900-f9823a0e8e74`
Grouped report: `Docs/researches/groups/group-001900-f9823a0e8e74_research.md`

## `sources/bpf-next/drivers/hwspinlock/sun6i_hwspinlock.c`
Allwinner sun6i-compatible backend with optional debugfs exposure of supported lock count. It reads a somewhat messy SoC status encoding to infer 32/64/128/256 lock counts, deasserts reset and enables AHB clock, populates `bank->lock[i].priv`, and registers with the generic core. Dependencies are clocks, reset control, OF, debugfs, and the hwspinlock framework. The main study/risk area is the `SYSSTATUS` interpretation: the code documents conflicting datasheets and hard-codes a pragmatic decoding rule, so hardware bring-up correctness depends on that assumption.
