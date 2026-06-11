## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h`

Partial view of a generated AMD VCN 5.0.0 register bitfield header. This chunk contains only preprocessor `#define`s for register field shifts and masks; there are no functions, structs, includes, or executable logic visible.

Purpose: provide symbolic bit positions and masks for programming AMD VCN/UVD video decode, encode, JPEG, clock-gating, interrupt, ring-buffer, VCPU, LMI, and reset registers. Driver code can combine these constants with MMIO register offsets from companion headers to read, modify, and write hardware registers without hard-coded bit numbers.

Important symbol groups:
- Clock gating and status: `SMP_SUVD_CGC_CTRL`, `SRE_SUVD_CGC_CTRL`, `UVD_SUVD_CGC_CTRL`, `UVD_CGC_STATUS`, `UVD_CGC_UDEC_STATUS`, `UVD_SUVD_CGC_STATUS`, `UVD_SUVD_CGC_STATUS2`, `CDEFE_SUVD_CGC_GATE`, `CDEFE_SUVD_CGC_GATE2`, `CDEFE_SUVD_CGC_CTRL`.
- Interrupt programming: `UVD_VCPU_INT_EN/STATUS/ACK`, `UVD_SYS_INT_EN/STATUS/ACK`, `UVD_SUVD_INT_EN/STATUS/ACK`, `UVD_SUVD_INT_*2`, `UVD_ENC_VCPU_INT_*`, `UVD_MASTINT_EN`, `UVD_VCPU_INT_ROUTE`.
- Firmware/host communication: `UVD_GPCOM_*`, `UVD_DRV_FW_MSG`, `UVD_FW_DRV_MSG_ACK`, `UVD_JPEG_GPCOM_*`.
- Ring buffers and command paths: `UVD_RB_BASE_*`, `UVD_RB_SIZE*`, `UVD_OUT_RB_*`, `UVD_AUDIO_RB_*`, `UVD_JRBC_*`, `UVD_RB_ARB_CTRL`.
- Reset/control/status: `UVD_CNTL`, `UVD_SOFT_RESET`, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`, `UVD_STATUS`, `UVD_ENC_PIPE_BUSY`, `UVD_FW_POWER_STATUS`.
- VCPU memory/cache control: `UVD_VCPU_CACHE_OFFSET/SIZE*`, `UVD_VCPU_NONCACHE_*`, `UVD_VCPU_CNTL`, `UVD_VCPU_PRID`, `UVD_VCPU_TRCE*`, `UVD_VCPU_IND_*`.
- LMI/addressing: many `UVD_LMI_*_64BIT_BAR_LOW/HIGH` macros expose 64-bit BAR halves; `UVD_LMI_CTRL`, `CTRL2`, `STATUS`, `URGENT_CTRL`, `ADP_SWAP_CNTL`, `MC_CREDITS`, VMID, latency, perfmon, and prefetch controls.
- JPEG decode: `UVD_JPEG_CNTL`, ring pointers/sizes, SPS/tier fields, JPEG interrupts, tiling/address config for GFX8/GFX10, output XY, soft reset, and preemption fence fields.

Dependencies: visible code depends only on the C preprocessor and integer constants. The `L` suffix makes masks long integer constants. Practical consumers likely pair these macros with register-address definitions and AMDGPU helper macros for field insertion/extraction, but those are not present in this chunk.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. It encodes the exact bit layout expected by VCN 5.0.0 firmware and hardware blocks. Kernel driver code using these symbols controls clock/power gating, reset sequencing, ring-buffer setup, interrupt routing/acknowledgement, VMID assignment, memory BARs, JPEG decode setup, and firmware message exchange.

Risks:
- Bitfield mistakes are high impact: a wrong mask or shift can reset the wrong block, miss/acknowledge the wrong interrupt, corrupt ring-buffer addressing, or program invalid memory routing.
- Several registers share similar layouts with different prefixes; copy/paste misuse between `EN`, `STATUS`, and `ACK` groups is easy.
- Ring-buffer base masks such as `0xFFFFFFC0L` and pointer/size masks with shift `0x4` or `0x6` imply alignment requirements; callers must preserve low bits correctly.
- Full-width masks like `0xFFFFFFFFL` should be handled carefully on hosts where `long` width/sign behavior matters, especially in mixed 32/64-bit expressions.
- This chunk starts mid-file, so include guards, address definitions, generation metadata, and neighboring macros are not visible.

Study notes:
- Treat each `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK` pair as a hardware field contract.
- Interrupt groups usually follow the pattern enable/status/ack with near-identical field names; compare masks before assuming they are identical, since some fields differ, such as `GPCOM_INT`.
- `addressBlock` comments divide the file by hardware sub-block: broadcast CDEFE, VCPU decode, LMI adapter, JPEG decode, JPEG SCLK decode, and JRBC.
- The repeated 64-bit BAR `LOW/HIGH` pairs show how hardware receives 64-bit addresses as two 32-bit registers.
- JPEG sections include both decode parameters and memory tiling/address-mode fields, making them relevant to buffer layout and GPU memory compatibility.
