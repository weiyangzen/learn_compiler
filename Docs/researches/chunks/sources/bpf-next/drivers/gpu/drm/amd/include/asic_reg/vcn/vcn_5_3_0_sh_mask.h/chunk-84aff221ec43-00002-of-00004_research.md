## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h`

This chunk is a generated-style AMD VCN 5.3.0 register bitfield header. It defines `#define` constants for register field shifts and masks used by DRM/AMDGPU code when programming or decoding VCN/UVD hardware registers. There is no executable logic here; the file is an ABI-facing hardware description layer for MMIO register access.

Important visible symbol groups:

- `*_SUVD_CGC_GATE` and `*_SUVD_CGC_GATE2`: clock-gating gate bit definitions for SUVD sub-blocks such as `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, codec-specific blocks (`H264`, `HEVC`, `VP9`, `AV1`), `FBC_*`, `MPBE*`, `CDEFE`, `SMPN_*`, and `MPCMIF`.
- `*_SUVD_CGC_CTRL`: clock-gating control mode bit definitions for the same families of VCN/SUVD sub-blocks. Many register variants share the same bit layout, e.g. `AVM_`, `DBR_`, `EFC_`, `ENT_`, `IME_`, `PPU_`, `SAOE_`, `SCM_`, `SDB_`, `SIT*_NXT_`, `SMPA_`, `SMP_`, `SRE_`, and `UVD_`.
- `UVD_CGC_CTRL3`: additional clock-gating control fields, including `CGC_CLK_OFF_DELAY`, `LCM*_MODE`, `MIF_MODE`, `VREG_MODE`, `PE_MODE`, `PPU_MODE`, `SMPATN_MODE`, `DRM_MODE`, and `VIDEO_ATOMIC_MODE`.
- `UVD_GPCOM_*`, `UVD_DRV_FW_MSG`, `UVD_FW_DRV_MSG_ACK`: firmware/driver command and message data registers with full-width data masks or small control fields.
- `UVD_VCPU_INT_*`, `UVD_SYS_INT_*`, `UVD_SUVD_INT_*`, `UVD_ENC_VCPU_INT_*`: interrupt enable/status/ack bit layouts. These expose separate fields for ring-buffer interrupts, semaphore faults, page faults, MIF/MPRD errors, AVM interrupts, firmware request/ack, SUVD function/error interrupts, and encoder buffer-manager interrupts.
- Ring buffer and context definitions: `UVD_RB_BASE_LO*`, `UVD_RB_BASE_HI*`, `UVD_RB_SIZE*`, `UVD_OUT_RB_*`, `UVD_AUDIO_RB_*`, `UVD_CTX_INDEX`, `UVD_CTX_DATA`, `UVD_CONTEXT_ID*`.
- Miscellaneous datapath/status registers: `UVD_STATUS`, `UVD_JOB_DONE`, `UVD_RB_ARB_CTRL`, `UVD_MPEG2_*`, `UVD_MPRD_INITIAL_XY`, `UVD_CLK_SWT_HANDSHAKE`, and `UVD_GP_SCRATCH0` through `UVD_GP_SCRATCH23`.

Dependencies and integration role are implicit C preprocessor use: downstream driver code includes this header and uses the `__SHIFT` and `MASK` constants to construct register values, extract fields from reads, acknowledge interrupts, configure clock gating, and set ring-buffer addresses/sizes. The constants pair each named field with its bit position and mask; callers must still apply shifts and masks correctly.

Risks:

- This chunk begins mid-definition (`_GATE__SCLR_MASK`), so the first visible line is incomplete relative to the full file.
- The file is highly repetitive, which makes copy/paste or generation errors hard to spot manually. A wrong mask or shift would silently program the wrong hardware bit.
- Several masks cover multi-bit fields, not single-bit flags, e.g. `UVD_SUVD_INT_*__*_FUNC_INT*_MASK`, `UVD_STATUS__VCPU_REPORT_MASK`, `UVD_MASTINT_EN__INT_OVERRUN_MASK`, `UVD_RB_SIZE__RB_SIZE_MASK`; callers must not treat all masks as booleans.
- Address-related fields such as `UVD_RB_BASE_LO*__SHIFT 0x6` and mask `0xFFFFFFC0L` imply alignment requirements. Misaligned ring-buffer programming would lose low bits.
- Interrupt enable/status/ack registers have similar names but distinct semantics; writing a status mask where an ack mask is required, or enabling an interrupt without handling/acking it, could cause stuck or noisy interrupts.
- High-bit masks use `L` constants such as `0x80000000L`; code using signed intermediates should avoid sign-extension assumptions and prefer unsigned register types.

Study notes:

- Read each register block as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`.
- Repeated `*_SUVD_CGC_CTRL` layouts suggest a common hardware template across VCN submodules.
- Interrupt groups follow a clear pattern: `*_INT_EN`, `*_INT_STATUS`, and `*_INT_ACK` usually mirror field positions.
- Ring-buffer base low registers mask off lower 6 bits, while size registers mask bits `4..22`; these are useful clues for buffer alignment and size encoding.
- This header is not a place for behavior changes unless matching hardware documentation or generated register tables are being updated.
