# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_global_conf_regs.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_global_conf_regs.h`
- Auto-generated MMIO offset table for the `PSOC_GLOBAL_CONF` block.
- Important layout: early registers cover boot/reset and firmware state; large indexed windows expose `SCRATCHPAD_0..31` and `SEMAPHORE_0..31`; midrange addresses hold app/bootloader/interrupt/strap/reset-source state; later ranges define extensive pad-control tables for 1.8V, 3.3V, default, and mux select entries.
- Dependency/integration: intended to be used with `psoc_global_conf_masks.h` for field packing and decoding. This is one of the highest-fanout integration headers in the set because it touches boot flow, interrupt routing, reset policy, and IO pad configuration. Study notes: the indexed register ranges strongly suggest helper macros or loops in client code; manual one-by-one handling would be error-prone.
