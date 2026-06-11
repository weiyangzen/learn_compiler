## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`

Partial view of a generated AMD DCN 2.1.0 register-offset header. This chunk is purely preprocessor data: symbolic register names mapped to MMIO or indexed-register offsets, plus companion `*_BASE_IDX` constants. Its purpose is to let DRM/AMDGPU display code address hardware blocks by stable symbolic names instead of raw literals.

Important visible symbol groups:
- `mmDIG2_*`, `mmDIG3_*`, `mmDIG4_*`: DIG/HDMI/AFMT/TMDS register banks for display output engines. Visible subgroups cover HDMI packet control, ACR, audio info, TMDS control, CRC/test pattern, lane enable, and force-disable.
- `mmDP2_*`, `mmDP3_*`, `mmDP4_*`: DisplayPort transmitter blocks. Symbols cover link control, pixel format/MSA fields, DPHY training/scrambling/CRC, secondary-data packet framing, MSE/MSO/DSC, and ALPM.
- `mmDC_*`, `mmUNIPHY*_*`, `mmLVTMA_*`, `mmBL_PWM_*`, `mmDC_GPIO_*`, `mmPHY_AUX_CNTL`: DCIO/chip-level plumbing for PHY routing, panel power sequencing, backlight PWM, GPIO/DDC/HPD/AUX pads.
- `mmDSC_TOP[0-5]_*`, `mmDSCCIF[0-5]_*`, `mmDSCC[0-5]_*`, `mmDC_PERFMON19-24_*`: six DSC engines with repeated control/status/PPS/error/buffer/perfmon register layouts.
- `mmDMCUB_*`: DMCUB microcontroller windows, interrupt/mailbox/scratch/timer/security/memory registers.
- `mmMCIF_WB2_*`: writeback memory client buffer management and buffer-address programming.
- `mmDCHVM_*`: HVM/IOMMU-related control/status.
- `ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`: legacy VGA indexed register IDs.
- `ixAZALIA_*`, `ixAUDIO_DESCRIPTOR*`, `ixSINK_DESCRIPTION*`, `ixAZF0STREAM*_*`: HDA/Azalia codec, pin, sink-info, CRC, and per-stream indexed registers.

Dependencies and integration role:
- This file is data-only and is meant to be consumed by other AMD display driver code that performs register reads/writes.
- The naming scheme ties each macro to a specific hardware IP block and instance; repeated blocks (`DIGn`, `DPn`, `DSCn`) suggest higher-level code can reuse the same programming flow with different macro families.
- `*_BASE_IDX` is part of the addressing contract; most blocks here use `2`, while `DCHVM`/VGA examples use `3`, so callers likely combine offset plus base-index selection.
- DSC and DMCUB entries are especially ABI-sensitive because firmware/driver coordination depends on exact mailbox, scratch, region, and PPS register layouts.

Risks:
- This is almost certainly auto-generated; manual edits would be brittle and can silently desynchronize driver code from ASIC documentation.
- The chunk begins mid-token (`ACKET_CONTROL1`), so it is not a complete file view; conclusions should stay limited to visible macro families.
- Instance-heavy repetition makes copy/paste mistakes easy if any surrounding code selects the wrong `DIG/DP/DSC` bank.
- No type safety: all semantics are encoded in names, so misuse is only caught at runtime on hardware.

Study notes:
- Read by address block, not linearly. Each `// addressBlock:` comment marks a hardware submodule boundary and is the best unit for understanding usage.
- The `DP*_DP_DSC_*` and standalone `DSCC*_*` groups are distinct: one is DP-link-side DSC integration, the other is the DSC compressor block itself.
- The DMCUB mailbox/window/scratch ranges are the most likely integration points for firmware interaction.
- For later cross-reference, pair this header with matching bitfield/mask headers and the display register access code; offsets alone do not describe field layout or programming sequence.
