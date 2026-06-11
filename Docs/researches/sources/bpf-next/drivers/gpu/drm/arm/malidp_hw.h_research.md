# Research: sources/bpf-next/drivers/gpu/drm/arm/malidp_hw.h

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/malidp_hw.h`
Shared hardware abstraction header for Mali-DP. It defines block/layer enums, format/layer/regmap structs, scaler config, feature bits, the `struct malidp_hw` vtable, `struct malidp_hw_device`, MMIO/IRQ helpers, pitch-alignment logic, scaling coefficient selection, enhancer coefficient initialization, AFBC modifier masks, and exported IRQ/format APIs. Integration role is central: almost every Mali-DP source file consumes these contracts; study note is that `bus_align_bytes`, MMU control offsets, and feature bits materially drive validation rules in plane/writeback code.
