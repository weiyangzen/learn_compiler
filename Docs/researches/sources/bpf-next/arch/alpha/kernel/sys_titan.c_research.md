# Research: sources/bpf-next/arch/alpha/kernel/sys_titan.c

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/kernel/sys_titan.c`
- Purpose: Machine support for TITAN-family systems (`titan_mv`, `privateer_mv`), covering interrupt masking/affinity, PCI setup, and platform late error IRQ registration.
- Important symbols/config: `titan_cached_irq_mask` uses set-bit == enabled semantics; `titan_cpu_irq_affinity[4]` and `titan_set_irq_affinity()` distribute device IRQs across CPUs; `titan_update_irq_hw()` writes TITAN CChip DIM CSRs with SMP-aware routing; `titan_dispatch_irqs()` converts bitmasks to SRM-style vectors.
- Dependencies/integration/risk: integrates with `core_titan`, error handling (`titan_register_error_handlers`, `cdl_check_console_data_log`), PCI probe-only mode, and legacy i8259/DMA init; `titan_device_interrupt()` is explicitly unimplemented, so non-SRM/non-overridden interrupt entry is a visible functional risk.
