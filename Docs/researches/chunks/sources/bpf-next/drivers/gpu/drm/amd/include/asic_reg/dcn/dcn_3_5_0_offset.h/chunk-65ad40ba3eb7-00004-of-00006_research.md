## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`

This chunk is a generated-style AMD DCN 3.5 register offset header. It defines preprocessor constants mapping display-controller register names to numeric MMIO/register offsets, plus paired `_BASE_IDX` constants. The visible portion covers display I/O blocks for AUX, VPG, AFMT, DME, DIG, DP, DCIO, GPIO/DDC/HPD, UNIPHY, and the beginning of PWRSEQ.

Important symbols are all `#define` register aliases, for example `regDIG0_HDMI_CONTROL`, `regDP0_DP_LINK_CNTL`, `regDCIO_CLOCK_CNTL`, `regDC_GPIO_HPD_MASK`, and `regDCIO_UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*`. Each register has a companion `*_BASE_IDX`, consistently `2` in this chunk. Address-block comments group related registers and provide hardware block names and base addresses, such as `dce_dc_dio_dp0_dispdec`, `dce_dc_dcio_dcio_chip_dispdec`, and `dce_dc_dcio_dcio_uniphy*`.

The file has no functions, types, includes, or executable logic in this chunk. Its dependency surface is through macro consumers elsewhere in the AMD DRM display driver, likely register access helpers that combine these offsets with base-index metadata. The visible macro naming convention encodes instance number and subsystem: `DIG0..4`, `DP0..4`, `VPG0..4`, `AFMT0..4`, `DME0..4`, and `UNIPHY1..4`.

Integration role: this header is ABI/binary-tooling relevant because the numeric constants are hardware-facing register addresses. Driver code using these macros will read/write specific DCN 3.5 hardware registers for HDMI/DP link control, audio packets, infoframes, stream attributes, training patterns, MST/MSE state, DSC, ALPM, GPIO/DDC/HPD, and PHY control. The repeated per-instance blocks show predictable offset spacing across display pipes.

Risks are mostly data-correctness risks, not algorithmic ones. A wrong offset or wrong `_BASE_IDX` can silently program the wrong hardware register. Manual edits are high risk because the structure is repetitive and easy to misalign. The chunk starts mid-definition around `DP_AUX4` and ends with an incomplete `regPWRSEQ0_DC_GPIO_PWRSEQ_EN`, so this partial view is not enough to verify include guards, generation provenance, complete register coverage, or consumers.

Study notes: treat this as source-of-truth register metadata, not as logic. When reading driver code, map register access macros back to these names to understand which display pipe or PHY instance is being touched. Pay attention to instance suffixes and address-block comments; many names differ only by `0..4`, while the offsets shift by regular blocks.
