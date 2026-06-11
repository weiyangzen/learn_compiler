# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pcsx-defs.h

Source group: `group-000779-6e59a1f23710`
Grouped report: `Docs/researches/groups/group-000779-6e59a1f23710_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pcsx-defs.h`
- Purpose: per-lane/per-port PCS register definitions for SGMII/1000BASE-X style PHY/PCS blocks, with family-aware address calculators and typed unions for autonegotiation, sync, state, polarity, and interrupt registers.
- Important symbols/configuration: many `static inline uint64_t CVMX_PCSX_*_REG(offset, block_id)` helpers compute addresses based on `cvmx_get_octeon_family()` and family masks. Core unions include `cvmx_pcsx_mrx_control_reg`, `mrx_status_reg`, `anx_*`, `sgmx_*`, `intx_reg`, `miscx_ctl_reg`, `rxx_states_reg`, and `tx_rxx_polarity_reg`.
- Dependencies: requires `cvmx_get_octeon_family()`, `OCTEON_*` family constants, `OCTEON_FAMILY_MASK`, and `CVMX_ADD_IO_SEG()`. Also declares external helper `__cvmx_interrupt_pcsx_intx_en_reg_enable`.
- Integration role: this is the family-aware accessor layer for the 1G PCS hardware. It abstracts differing register strides between CN68XX and earlier families while preserving register bitfield definitions for link bring-up, autonegotiation, and interrupt servicing.
- Risks: address generation is dynamic and family-sensitive, so wrong family detection or wrong `offset/block_id` usage lands on valid-looking but incorrect MMIO. The unions also preserve separate `cn52xx` layouts for interrupt registers, signalling hardware incompatibilities even inside one PCS family.
- Study notes: the file has two layers: first, address calculators with switch-on-family; second, unions describing register contents. The repetition shows the main hardware variation is address spacing, not register meaning, except for a few interrupt-register variants.
