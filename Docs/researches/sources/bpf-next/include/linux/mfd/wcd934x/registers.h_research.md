# Research: sources/bpf-next/include/linux/mfd/wcd934x/registers.h

Source group: `group-003781-a9985030d8a6`
Grouped report: `Docs/researches/groups/group-003781-a9985030d8a6_research.md`

## `sources/bpf-next/include/linux/mfd/wcd934x/registers.h`
- Purpose: hardware ABI header for Qualcomm WCD934x codecs, covering register addresses, bitfields, IRQ numbering, and Slimbus port/window definitions.
- Important symbols: absolute register constants across analog, digital, RX/TX path, clock/reset, boost, mux, MBHC, IRQ, and Slimbus blocks; helper macros for indexed registers and masks; `WCD934X_NUM_IRQS`.
- Dependencies/integration: no includes here, but it assumes `BIT`/`GENMASK`; it is meant to be consumed by the WCD934x family driver and codec subcomponents.
- Risks: visible duplicate macro definitions and some reused/inconsistent addresses make this a fragile macro surface; the file is large enough that accidental use of the wrong block’s mask is easy.
- Study notes: split it mentally into top-level power/clock, analog/MBHC, codec TX/RX pipelines, and Slimbus transport registers.
