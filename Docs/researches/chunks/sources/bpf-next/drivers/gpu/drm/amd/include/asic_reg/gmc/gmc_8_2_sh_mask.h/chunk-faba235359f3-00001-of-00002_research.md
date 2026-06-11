## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_2_sh_mask.h`

This is a generated-style AMD GPU register bitfield header for the GMC 8.2 memory controller block. It contains only preprocessor constants: each hardware register field is represented as a `*_MASK` and matching `*__SHIFT` macro for extracting, setting, or testing bitfields in 32-bit MMIO register values.

Important symbol families visible in this chunk include:

- `MC_CONFIG`, `MC_CONFIG_MCD`, `MC_CG_CONFIG*`: memory-channel write/read enable controls, index-mode enables, and clock-gating configuration.
- `MC_ARB_*`: memory-controller arbitration, aging, retry/replay, ECC/GECC, refresh, timing, power, busy-status, latency, and grouping controls.
- `MC_CITF_*`: client interface credits, return modes, DAGB delay, write/read throttling, performance monitor, and clock-gating fields.
- `MC_HUB_*`: hub read/write datapath controls, status, credits, idle/atomic idle status, client-specific request/write datapath controls, and blackout/stall behavior.
- `MC_RPB_*`: request/return path buffer configuration, arbitration, write-combine, queue mapping, performance counters, and TCI controls.
- `MC_SHARED_*`: channel mapping/remapping, virtualization flags, blackout control, active VF/PF identifiers.
- `MC_VM_*`: framebuffer, AGP, system aperture, DC write regions, L1 TLB controls/debug/status, and VM steering fields.
- `MC_XPB_*`: crossbar/peer/P2P routing, aperture maps, peer system BARs, write-combine buffer status, interface config/status, clock gating, and routing reset/stall controls.
- `MC_XBAR_*`: crossbar address decode, remote routing, credits, channel remapping, arbitration, and burst configuration.

There are no functions, structs, includes, or runtime dependencies in the visible chunk beyond the C preprocessor. Its integration role is to provide symbolic bit definitions consumed by AMD DRM/GMC driver code when programming or decoding ASIC registers. The companion address/register-name header is not shown here, so this file only describes field layout, not register offsets.

Main risks are hardware-coupled correctness and macro consistency. A wrong mask or shift can silently program the wrong hardware bit, misdecode status, or corrupt memory-controller setup. Many repeated field layouts differ subtly by client or channel, so copy/paste edits are risky. Several reserved/debug/TBD fields are exposed as macros, which can tempt callers to write undocumented bits. The file is also chunked and ends mid-definition at `MC_XBAR_ARB_MAX_B...`, so this view is incomplete.

Study notes: treat macro names as `REGISTER__FIELD_MASK` plus `REGISTER__FIELD__SHIFT`. Use the mask before shifting when extracting, and preserve unrelated bits on writes. Pay attention to repeated per-channel/per-client families such as `MCDW/MCDX/...`, `SDMA0/SDMA1`, `VCE0/VCE1`, `RDREQ/WDP/WRRET`, and `GFX/SYS/OTH`; similar names do not always imply identical field positions or semantics.
