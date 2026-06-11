# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dkl_phy_regs.h

Source group: `group-001656-b56168827c29`
Grouped report: `Docs/researches/groups/group-001656-b56168827c29_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dkl_phy_regs.h`
- Purpose: register-description header for Dekel PHY access in i915. It models PHY register addresses as `struct intel_dkl_phy_reg { reg:24, bank_idx:4; }`, separating the 4KB MMIO aperture address from the bank selector needed to reach the larger internal PHY space.
- Important symbols: `_DKL_PHY{1..6}_BASE`, `DKL_REG_MMIO()`, `_DKL_REG()`, `_DKL_REG_LN()` build per-port/per-lane register descriptors; `HIP_INDEX_REG()` and `HIP_INDEX_VAL()` define how the upper bank bits are programmed. The rest of the file is mostly bitfield definitions for PLL, PCS, TX, DP mode, and common microcontroller registers.
- Dependencies: uses Linux `u32` and i915 register helper macros from `intel_display_reg_defs.h` such as `_MMIO`, `_PORT`, `REG_BIT`, `REG_GENMASK`, `REG_FIELD_PREP`.
- Integration role: this is a pure hardware-description layer consumed by PHY programming code elsewhere. Callers are expected to write `__reg.reg` via the MMIO aperture and separately program the HIP index register using `__reg.bank_idx`.
- Risks: address computation assumes PHY base addresses are evenly spaced and that lane register offsets differ linearly. There is also an obvious macro defect: `DKL_CLKTOP2_HSCLKCTL(rc_port)` names `rc_port` but expands `_DKL_REG(tc_port, ...)`, which would fail or mis-expand if used. Another visible footgun is the misspelled `DKL_TX_DE_EMPAHSIS_COEFF_MASK`, which can fragment call-site naming.
- Study notes: the key concept is the banked addressing scheme. Trace `_DKL_REG_BANK_OFFSET()`, `_DKL_REG_BANK_IDX()`, and the comment above `HIP_INDEX_REG()` first; the rest of the file is standard register/bit encoding built on top of that mechanism.
