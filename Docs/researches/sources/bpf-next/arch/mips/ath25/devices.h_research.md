# Research: sources/bpf-next/arch/mips/ath25/devices.h

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/ath25/devices.h`
Purpose: shared ATH25 declarations and helpers.

Important symbols/configuration: `ATH25_REG_MS()` field extractor; `ATH25_IRQ_CPU_CLOCK`; `enum ath25_soc_type`; externs for `ath25_soc`, `ath25_board`, `ath25_irq_dispatch`; helpers `is_ar2315()` and `is_ar5312()`.

Dependencies: current CPU type from `current_cpu_data`.

Integration role: common interface header for ATH25 sources.

Risks: `is_ar2315()` uses `CPU_4KEC` as the sole selector, so backend choice is tightly coupled to CPU-core identity.

Study notes: read this before the ATH25 backend files to understand the split.
