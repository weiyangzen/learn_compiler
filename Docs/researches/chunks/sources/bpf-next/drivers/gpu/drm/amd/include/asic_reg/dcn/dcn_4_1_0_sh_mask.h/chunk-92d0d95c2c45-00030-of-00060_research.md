## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a partial view of an AMD DCN 4.1.0 ASIC register shift/mask header. It contains C preprocessor constants defining bit positions (`__SHIFT`) and bit masks (`_MASK`) for 16-bit hardware register fields in the display PHY/PCS/PMA path, especially `DPCSSYS_CR0_LANE3`, `RAWCMN`, and `RAWLANE0` blocks.

Important symbols are organized by register comment markers such as `//DPCSSYS_CR0_LANE3_DIG_ASIC_TX_OVRD_IN_1`. Each register exposes field-level constants, for example transmit override fields (`REQ`, `PSTATE`, `RATE`, `WIDTH`, `MPLLB_SEL`, `DATA_EN`), analog TX controls (`TX_ANA_*`, DCC DAC, termination code, EQ overrides), RX statistics/counters, PLL/SSC override controls for `MPLLA` and `MPLLB`, raw lane PCS/PMA bridge controls, FSM fast-path flags, and IRQ status/clear/mask bits.

The dominant pattern is:

```c
#define REGISTER__FIELD__SHIFT 0xN
#define REGISTER__FIELD_MASK   0xNNNNL
```

This is intended for low-level register access helpers that compose or extract fields by shifting values and applying masks. The file itself has no functions, types, includes, or executable logic in the visible chunk; its dependency direction is outward: AMDGPU/DCN driver code depends on these constants to program hardware registers consistently with the ASIC register specification.

Integration role: this header is ABI/binary-tooling relevant because these constants encode the exact bit layout expected by DCN 4.1.0 hardware. Incorrect masks or shifts can cause misprogramming of display PHY state machines, PLLs, lane power states, link training, RX adaptation, analog calibration, IRQ handling, or test/ATE paths. The visible macros appear machine-generated or specification-derived and cover tightly packed 16-bit registers.

Risks and sharp edges:
- The chunk begins mid-definition (`C_TX_OVRD_IN_0__WIDTH_OVRD_EN__SHIFT`), so surrounding file context and include guards are not visible.
- Reserved fields are explicitly defined; callers must avoid writing arbitrary values into them unless hardware documentation requires it.
- Many similarly named fields exist across lane/ASIC/PCS/PMA/ATE variants, so copy-paste mistakes between `LANE3`, `RAWLANE0`, `PCS_XF`, and `PMA_XF` groups would be easy.
- Several fields use paired value/override-enable bits; setting only the value bit without its `*_OVRD_EN` companion likely has no effect.
- Some names appear typo-prone or possibly specification-preserved, such as `SHIFT_MASTER_LANE_ORVD_EN`; consumers must use the exact macro spelling.

Study notes: read each block as a hardware register schema, not as normal hand-written C. The suffix before `__FIELD` is the register name, and `_MASK` gives the bitfield width/location. For driver changes, trace actual use sites rather than modifying these constants directly; edits should normally come from regenerated ASIC register definitions or vendor register database updates.
