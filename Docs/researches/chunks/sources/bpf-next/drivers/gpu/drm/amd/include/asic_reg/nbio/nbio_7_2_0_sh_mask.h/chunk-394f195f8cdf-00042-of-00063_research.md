## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMD GPU NBIO 7.2.0 register bitfield header. It defines C preprocessor constants for register field shifts and masks, primarily for PCIe/NBIO control, status, strap, reset, clock/power management, performance counters, PRBS test, CCIX, SDP, CAM, and DMA dropped-log registers. The file itself contains no executable logic; its role is ABI/hardware-interface description for code that reads or writes MMIO/SMN registers.

Important symbol pattern: each register field appears as:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

Visible register groups include `BIFP6_PCIE_*`, `PCIE_*`, `SWRST_*`, `CPM_*`, `LC_CPM_*`, `FASTREG_APERTURE`, `NBIO_*`, `CAM_*`, and DMA dropped log fields. Many masks cover full 32-bit words, such as `PCIE_RESERVED__RESERVED_MASK`, `PCIE_SCRATCH__PCIE_SCRATCH_MASK`, and PRBS/error counter masks. Others encode packed bitfields, for example PCIe config payload/read-request overrides, L1 substates, link equalization controls, reset enables, and per-port clock gating.

Dependencies are implicit: consumers need matching register-address definitions from companion AMD ASIC register headers, plus kernel DRM/AMDGPU register access helpers that apply these masks and shifts. This header depends on the convention that mask and shift names exactly match generated register names used elsewhere.

Integration role is low-level and hardware critical. Driver code can use these constants to construct read-modify-write values, decode status registers, configure PCIe straps/features, trigger or permit software resets, manage link/clock/power behavior, and inspect diagnostic counters. It also provides stable symbolic names for fields that would otherwise be hard-coded bit positions.

Risks are mostly correctness and synchronization risks. A wrong mask or shift can silently program the wrong hardware bits, causing PCIe training failures, reset misbehavior, power-management bugs, lost interrupts, or broken diagnostics. Because this chunk starts and ends mid-file, it includes partial/truncated content: the leading `AP_LTR_SUPPORTED__SHIFT` appears without its full macro context, and the final `NP_DMA_DROPPED_LOG_LOWER...` macro is cut off. Do not treat the chunk as a complete header view.

Study notes: this is best read as a register map, not hand-written driver logic. Track fields by address block comments such as `nbio_pcie0_pciedir`, `fastreg_cfgdec`, and `misc_cfgdec`. Pay special attention to paired reset command/control/enable masks in `SWRST_*`, PCIe capability straps in `PCIE_STRAP_*`, and power/clock controls in `CPM_*` and `LC_CPM_*`, since those are likely to affect bring-up, suspend/resume, and link stability.
