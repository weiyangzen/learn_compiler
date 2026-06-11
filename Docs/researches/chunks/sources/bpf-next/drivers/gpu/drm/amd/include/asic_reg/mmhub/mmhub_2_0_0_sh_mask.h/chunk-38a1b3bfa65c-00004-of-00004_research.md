## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h`

This chunk is the tail of an AMDGPU MMHUB 2.0 register field shift/mask header. It defines preprocessor constants for bit positions and masks used when programming or decoding MMHUB/MMVM/MMUTCL2 registers. There are no functions, types, or runtime logic here; its role is ABI-adjacent hardware register description for driver code.

Important symbols/configuration visible:

- `MMVM_PCIE_ATS_CNTL_VF_2` through `MMVM_PCIE_ATS_CNTL_VF_31` expose `ATC_ENABLE` at bit 31 with mask `0x80000000L`, likely per virtual function register fields.
- `MMUTCL2_CGTT_CLK_CTRL` defines clock-gating timing/override fields:
  - `ON_DELAY`, `OFF_HYSTERESIS`
  - `SOFT_OVERRIDE_EXTRA`, `MGLS_OVERRIDE`
  - `SOFT_STALL_OVERRIDE`, `SOFT_OVERRIDE`
- `MMMC_SHARED_ACTIVE_FCN_ID` identifies active function state with `VFID` bits 0-4 and `VF` at bit 31.
- Shared PF decode block fields cover MMIO aperture, PCI control/arbitration, top-of-DRAM, FB offset, system aperture default address, steering, reset requests, memory power timings, cacheable/local HBM ranges, and APT control.
- Shared VC decode block fields cover framebuffer/AGP location registers, system aperture low/high logical addresses, and `MMMC_VM_MX_L1_TLB_CNTL` L1 TLB behavior.
- ATC L2 performance counter fields include low/high counter values, compare value, counter configuration, trigger control, clear/enable bits, and saturation behavior.

Dependencies are purely textual C preprocessor use. Consumers are expected to combine these constants with register addresses from companion headers and with standard AMDGPU register access helpers. This file depends on the broader convention that `__SHIFT` values define field offsets and `__MASK` values define already-shifted bitmasks.

Integration role: this header lets MMHUB driver code manipulate hardware registers without hard-coded numeric bit positions. It is especially relevant to GPU virtual memory setup, PCI ATS/ATC behavior, SR-IOV VF/PF state, framebuffer/system aperture configuration, L1 TLB control, clock-gating control, and performance counter programming.

Risks and gotchas:

- The chunk begins mid-definition: `NTL_VF_1__ATC_ENABLE_MASK` is visible without its full register prefix or matching shift in this prompt.
- Mask constants use `L` suffix; callers should be careful with signedness and width when composing 32-bit register values.
- Many fields are full-width or high-bit masks, so accidental use without masking/shift helpers can corrupt unrelated register bits.
- Repeated VF definitions are mechanically similar; copy-paste or generator errors would be hard to spot manually.
- This file ends with `#endif`, so it is the closing portion of a guarded header, but the guard name is not visible in the chunk.

Study notes: treat this as generated hardware metadata, not business logic. The useful way to read it is by address block: PCI ATS per-VF enable, MMUTCL2 clock gating, shared PF/VC virtual memory aperture setup, then ATC L2 perf counters. To understand behavior, follow downstream usages of these macros in AMDGPU MMHUB/MMVM initialization and register programming code.
