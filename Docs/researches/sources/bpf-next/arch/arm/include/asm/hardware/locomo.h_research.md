# Research: sources/bpf-next/arch/arm/include/asm/hardware/locomo.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/hardware/locomo.h`
Purpose: definitions for the Sharp LoCoMo companion chip. It exposes register offsets and bitfields for DAC/SPI/GPIO/keyboard/frontlight/backlight/audio/LED blocks, device IDs, `struct locomo_dev`/`struct locomo_driver`, and helper APIs for GPIO, DAC, and frontlight control. Integration role is a small bus/subdevice framework around one SoC companion ASIC. Risks/study: access macros use 16-bit volatile MMIO semantics, so width assumptions matter.
