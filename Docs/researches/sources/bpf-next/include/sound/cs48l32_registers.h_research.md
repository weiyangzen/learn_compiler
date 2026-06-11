# Research: sources/bpf-next/include/sound/cs48l32_registers.h

Source group: `group-003850-cca495d3c5ef`
Grouped report: `Docs/researches/groups/group-003850-cca495d3c5ef_research.md`

## `sources/bpf-next/include/sound/cs48l32_registers.h`
- Purpose: large register-address and bitfield catalog for `CS48L32`, including DSP memory windows and IRQ/status/control registers.
- Important symbols/configuration: register addresses from device ID and clock blocks up through DSP X/Y/P memory windows; field masks/shifts like `CS48L32_SYSCLK_SRC_MASK`, `CS48L32_FLL_EN_MASK`, `CS48L32_MIXER_SRC_MASK`; DSP/firmware-related address ranges such as `CS48L32_DSP1_XMEM_PACKED_0` and `CS48L32_DSP1_PMEM_LAST`.
- Dependencies: preprocessor only; intended to be consumed by driver/regmap code.
- Integration role: this is the binary-tooling-relevant map for firmware loading, DSP memory access, mixer routing, EQ/DRC programming, FLL configuration, GPIO, and IRQ handling.
- Risks: address space is wide and heterogeneous, from small control registers to multi-megabyte DSP windows. Some comments reference intermediate control registers not defined as address macros in the visible snippet, so code likely computes or separately knows those offsets. Misusing packed vs unpacked DSP memory ranges would be easy.
- Study notes: split mental model into control plane (`0x0000`-ish, `0x1c00`, `0x180xx`) and DSP/data plane (`0x2000000+`). The repeated `*_INPUT1` blocks encode audio routing crossbars.
