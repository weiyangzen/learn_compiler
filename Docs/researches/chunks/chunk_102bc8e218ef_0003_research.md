# Chunk Research: chunk_102bc8e218ef_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 4738-7222

## Scope

This chunk is a middle slice of the generated AMD DPCS 4.2.2 shift/mask header. It contains only C preprocessor `#define` constants and register-block comments; there are no functions, structs, enums, executable statements, or include-guard boundaries in this range.

The chunk starts inside the `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*` macro series at reserved register 15 and continues through complete reserved macro-control blocks for `UNIPHY2`, `UNIPHY3`, and `UNIPHY4`. It then enters the `dpcssys_cr0_rdpcstxcrind` address block and defines bit shifts and masks for CR0 supervisor digital/analog PLL, reference clock, RTUNE, ASIC interface, lane0 TX override, TX power control, DCC DAC, clock alignment, LBERT, and the start of RX statistic match-control fields.

The requested range ends mid-register at `DPCSSYS_CR0_LANE0_DIG_RX_STAT_MATCH_CTL0`: its four `__SHIFT` macros are visible in this chunk, while the matching `*_MASK` macros begin on line 7223 outside the range.

## APIs And Data Defined

- The public API is a generated macro namespace of `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` constants.
- Shift constants are small bit positions such as `0x0`, `0x8`, or `0xf`; mask constants are hexadecimal bit ranges with an `L` suffix, commonly 16-bit masks for CR0 register fields and full 32-bit masks for UNIPHY reserved macro-control registers.
- The chunk contains 2,077 visible `#define` lines spanning 396 visible register names. Most complete fields appear as paired shift/mask definitions, except the final partial `DPCSSYS_CR0_LANE0_DIG_RX_STAT_MATCH_CTL0` boundary.
- `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED15` through `RESERVED57`, and all `DCIO_UNIPHY2/3/4_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57`, each expose one full-register field named `UNIPHY_MACRO_CNTL_RESERVED` at shift `0x0` with mask `0xFFFFFFFFL`.
- `DPCSSYS_CR0_SUP_DIG_*` macros expose supervisor digital control/status fields for ID code, reference clock override, prescaler override, PLL A/B override and ASIC input state, spread-spectrum clocking peak/stepsize values, charge-pump controls, supervisor override input/output, level controls, debug selection, bandgap, RTUNE, and analog override outputs.
- `DPCSSYS_CR0_SUP_ANA_*` macros expose analog control fields for prescaler, RTUNE, bandgap, switch power measurement, MPLLA/MPLLB miscellaneous controls, override controls, ATB measurement selectors, PLL control registers, and reserved analog control registers.
- `DPCSSYS_CR0_SUP_DIG_MPLLA_MPLL_PWR_CTL_*` and matching `MPLLB` macros define MPLL power-control override, status, DAC max range, lock/stable/power timers, calibration, analog DAC output, and spread-type fields.
- `DPCSSYS_CR0_LANE0_DIG_ASIC_*` macros define lane0 ASIC-facing override/input/output bitfields for lane loopback, TX request/pstate/rate/width/data enable, MPLLB select, RX detect, disable/reset/invert/LPD, TX cursor/pre/post controls, HDMI mode, DC coupling, PMA FIFO, MPHY mode, repeater/master-lane signalling, shift acknowledgement, and RX override/status fields.
- `DPCSSYS_CR0_LANE0_DIG_TX_PWRCTL_*` macros define TX power-state bitfields for P0, P0s, P1, and P2, plus TX power-up timing, RX-detect timing, DCC CR bank address/data, DCC DAC controls, DAC range/select/ack/address.
- The final visible TX/RX utility macros cover TX clock alignment (`TX_NUM_2UI_SHIFTS_*`, `TX_FIFO_BYPASS`), TX LBERT pattern/error controls, RX statistic load value, RX data mask, and the first four shift definitions for RX statistic match control 0.

## Control Flow

There is no runtime control flow inside this chunk. It is compile-time data used by driver code that reads, writes, or updates hardware registers.

The typical consuming flow is:

1. DPCS/DCN AMDGPU display code includes this `*_sh_mask.h` header together with the corresponding DPCS offset header.
2. Register helper macros token-paste register and field names to find `__SHIFT` and `_MASK` constants.
3. Callers use the shift/mask constants to construct field values, isolate field values from MMIO reads, or update bitfields without disturbing neighboring bits.
4. Hardware state changes occur only in the consuming register-access code, not in this header.

Because these macros are consumed through preprocessor token construction, naming is part of the API. A field rename can break compilation even when the numeric mask stays unchanged.

## State And Data Effects

- This chunk has no mutable state and performs no reads or writes.
- Consumers use the constants to affect DPCS hardware state, especially UNIPHY macro reserved registers, CR0 supervisor PLL/reference-clock control, analog PLL and bandgap state, RTUNE calibration, lane0 TX/RX overrides, and TX power sequencing.
- Many supervisor and lane override registers pair a value field with an override-enable field, for example `*_OVRD_EN`, `*_OVRD_IN_EN`, or `EN_*`. Consuming code must set both value and enable bits consistently for manual override behavior.
- Status-style fields such as MPLL FSM/lock/status, RTUNE status, clock-detect results, TX acknowledgements, RX adaptation status, and DCC DAC acknowledgement are read-facing state descriptions. The header does not specify read/write permissions.
- Timing fields such as MPLL lock/stable timers, BG/ref power-up timers, RTUNE counters, and TX power-up/RX-detect timers encode hardware sequencing delays. Incorrect field placement in consumers can alter analog bring-up timing.
- Reserved fields are explicitly represented in many registers. These masks are useful for full-field decode but are risky as write targets unless the hardware specification explicitly permits writing those bits.

## Dependencies

- The matching register-offset header for this ASIC/IP block is expected to provide register addresses for the names whose fields are defined here, likely alongside this file under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/`.
- Consuming code depends on AMDGPU display register helpers that combine offset constants with these field masks/shifts for MMIO read-modify-write operations.
- The macro naming convention depends on AMD generated-header patterns: `<REG>__<FIELD>__SHIFT` and `<REG>__<FIELD>_MASK`.
- Hardware semantics depend on the DPCS 4.2.2 register database, not this header alone. This file exposes bit positions but not reset values, access permissions, side effects, or required sequencing.
- The CR0 lane0 definitions imply parallel lane/register blocks elsewhere in the oversized header for other lanes or later CR instances; this chunk covers only the visible CR0/lane0 portion.

## Risks And Invariants

- The main invariant is exact bitfield fidelity. A one-bit shift or mask error can silently program the wrong analog, PLL, clock, or lane control bit.
- Shift/mask pairs must remain synchronized. For a field with shift `n`, its mask must cover the same bit range at position `n`; generated consumers usually trust this pairing.
- The final register in range is intentionally incomplete at the chunk boundary. `DPCSSYS_CR0_LANE0_DIG_RX_STAT_MATCH_CTL0__PTTRN_MSK_CR1A_4_0__SHIFT`, `PTTRN_CR1A_4_0__SHIFT`, `DATA_MSK_19_16__SHIFT`, and `SCOPE_DLY__SHIFT` appear here, but their masks are outside this chunk.
- UNIPHY reserved macro-control registers use full 32-bit masks. Automated tooling must not assume all registers in this file are 16-bit just because many CR0 fields use masks no wider than `0x0000FFFFL`.
- A/B PLL blocks are highly symmetric. Copy/paste or generator drift between `MPLLA` and `MPLLB` names can compile but route controls to the wrong PLL.
- Value/override-enable pairs are easy to misuse: setting only the value bitfield without the corresponding override-enable field may have no hardware effect, while setting an override-enable bit with stale value bits can force unintended state.
- Timing and power-control fields affect analog bring-up and link stability; bulk writes that include reserved bits or stale timer fields are higher risk than narrow read-modify-write updates.
- Lowercase analog field names such as `ctr_*`, `ovrd_*`, and `sup_*` coexist with uppercase digital field names. Case changes are ABI-visible to token-pasting macros.

## Unresolved Cross-Chunk References

- Lines before 4738 contain the beginning of the `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*` series, including reserved registers 0-14 and the larger context for the `UNIPHY1` address block.
- Lines after 7222 contain the missing masks for `DPCSSYS_CR0_LANE0_DIG_RX_STAT_MATCH_CTL0` and continue into later RX statistic/control registers.
- Register offsets and base indices are not present in this chunk, so absolute MMIO addresses cannot be resolved from this report alone.
- Reset values, access types, volatile/latched behavior, and hardware sequencing requirements are not encoded by these macros and must be taken from the ASIC register specification or consuming driver code.
- Similar definitions for other lanes, CR instances, or DPCS blocks may appear in other chunks; cross-lane symmetry should be verified before assuming lane0 fields apply universally.
