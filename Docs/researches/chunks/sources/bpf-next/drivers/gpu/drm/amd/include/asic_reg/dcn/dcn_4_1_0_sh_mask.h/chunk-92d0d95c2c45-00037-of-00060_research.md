## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style C header fragment defining bit-field `__SHIFT` and `_MASK` macros for AMD DCN 4.1.0 display/controller PHY registers. It contains no functions or types; its purpose is to provide named constants for packing, extracting, and modifying 16-bit register fields in low-level AMDGPU/DCN code.

Important visible symbol families:

- `DPCSSYS_CR1_LANE1_*`: late Lane 1 definitions for RX adaptation/status, analog TX/RX override/status, TX/RX analog control, ATB measurement, VCO/CDR, slicer, DAC, DFE, CTLE, VGA, and power override fields.
- `DPCSSYS_CR1_LANE2_*`: Lane 2 definitions beginning at ASIC lane/TX/RX override inputs and outputs, ASIC-facing inputs/outputs, TX/RX power control, VCO calibration, CDR/DPLL, RX adaptation control, and RX statistics.
- Each register field generally appears as a pair:
  - `...__FIELD__SHIFT`
  - `...__FIELD_MASK`
- Most masks are 16-bit register slices ending in `L`, such as `0x0001L`, `0x7FFFL`, `0xFFFFL`.
- Repeated register patterns appear across lanes, especially RX adaptation and RX statistics fields, indicating per-lane duplicated hardware layouts.

Dependencies are implicit preprocessor usage only. This chunk depends on consumers knowing the corresponding register addresses from other headers or tables; this file only defines field positions and masks, not MMIO offsets, accessors, or register write semantics.

Integration role: these macros are ABI/binary-tooling relevant because they encode hardware register layout. Driver code can use them with register read/modify/write helpers to isolate fields like power state enables, CDR/VCO calibration controls, DFE tap values, TX/RX override enables, statistic counters, and status bits. The file acts as a contract between source code and the DCN 4.1.0 hardware register specification.

Risks and cautions:

- A wrong shift or mask silently corrupts adjacent hardware fields.
- Many fields are reserved or named `NC`; writing nonzero values to those masks may be unsafe unless hardware documentation says otherwise.
- Several fields have paired value and override-enable bits; setting a value without its override enable may have no effect, while setting override enables unintentionally may bypass normal hardware control.
- Repeated lane definitions invite copy/paste drift; Lane 1 and Lane 2 names are similar but not interchangeable.
- Multiword fields are split across registers, for example timing values or reference load values; consumers must combine them carefully.

Study notes: read macro names hierarchically: `DPCSSYS_CR1_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_3__DFE_EN_MASK` means CR1 Lane 2, digital RX adaptation-control register `ADPT_CFG_3`, field `DFE_EN`. For field extraction, mask first and shift down; for field insertion, shift left and mask. This chunk is best studied alongside the matching register-address header and the driver access macros that consume these `_SHIFT`/`_MASK` definitions.
