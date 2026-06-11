## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMD NBIO 6.1 register bitfield header. It defines C preprocessor macros for register field shifts and masks, mostly 16-bit `0xFFFFL`-style values, for `DWC_E12MP_PHY_X4_NS_X4_0_*` PHY/register blocks. There are no functions, structs, or executable logic visible.

Important symbol groups visible:

- `...LANEX_DIG_RX_ADPTCTL_*`: RX adaptation control configuration and status fields. Covers adaptation timers/configuration (`ADPT_CFG_0` through `_9`), CTLE/VGA/ATT/DFE enable and threshold fields, reset controls, adaptation status fields, DFE tap status, slicer controls, VDAC offsets, and error/bypass offsets.
- `...LANEX_DIG_RX_STAT_*`: RX statistics and pattern-matching controls. Includes sample counters, statistic counter enables, match masks/patterns, clock/control bits, delay selection, valid-loss clear/control, and multiple `STAT_CNT_*` fields.
- `...LANEX_DIG_ANA_TX_*` and `...LANEX_ANA_TX_*`: TX analog override, power, termination, equalization, loopback, clock, ATB, vboost, and measurement controls.
- `...LANEX_DIG_ANA_RX_*` and `...LANEX_ANA_RX_*`: RX analog override, power, VCO/CDR, calibration, DAC, AFE ATT/VGA/CTLE, scope, slicer, IQ phase, ATB, DCC, termination, and misc controls.
- `...RAWCMNX_DIG_MEM_CMN{2,3,4}_B*_R*`: repeated raw common memory register fields, each exposing a single `DATA` field with shift `0x0` and mask `0xFFFFL`.

Dependencies are purely preprocessor-level: consumers need these macros plus corresponding register address definitions and MMIO/register access helpers elsewhere. The naming convention encodes register block, register name, field name, and whether the macro is a `__SHIFT` or `_MASK`.

Integration role: this header is hardware-interface metadata for AMD GPU/NBIO driver code. Callers use masks and shifts to compose or decode register values for PHY configuration, adaptation, statistics, analog override, calibration, and raw memory access. Because these constants map directly to hardware bit layouts, they are ABI/binary-tooling relevant for MMIO correctness.

Risks and cautions:

- The chunk begins and ends mid-file, so surrounding include guards, address macros, generator context, and adjacent fields are not visible.
- Reserved fields are explicitly named and masked; driver code should avoid writing non-reset values into reserved bits unless hardware docs require it.
- Most masks are 16-bit, but callers must still use correct register width and preserve unrelated bits during read-modify-write.
- Field names are long and mechanically generated; mistakes in copy/paste or using a similarly named TX/RX/ANA/DIG macro would silently target the wrong bitfield.
- Some names look hardware-specific rather than polished C API names, e.g. `ASM1_DON` in `ATT_STATUS` versus `ASM1_DONE` elsewhere, and `shor_en_reg`; treat them as register-spec names, not typos to “fix” locally.

Study notes: read these macros as a register map, not as algorithmic code. For each field, the usable value width is implied by `mask >> shift`; for example many enable bits are single-bit masks, while fields such as `TX_ANA_CTRL_ATTEN_*`, `RX_ANA_CDR_FREQ_TUNE`, DFE tap status, and raw memory `DATA` span multiple bits. The repeated raw memory banks suggest indexed/common-memory access patterns elsewhere, but this chunk only defines the bit layout, not access sequencing.
