## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`

This chunk is a C preprocessor register bitfield map for AMD MMHUB 9.4.1-era hardware. It defines `__SHIFT` and `_MASK` constants for hardware register fields; there are no functions, structs, includes, or runtime logic visible in this slice.

Important symbol groups:

- `MMEA4_GMI_*` and `MMEA4_IO_*`: read/write arbitration controls, client-to-group maps, urgency masking for `CID0`-`CID31`, priority aging/queuing/fixed/urgency coefficients, quantization thresholds, burst and combine-flush controls.
- `MMEA4_ADDRNORM*`: address normalization base/limit/offset fields, DRAM/GMI hole controls, NP2 channel config, and global hash interleave controls.
- `MMEA4_ADDRDEC*`: address decoder configuration for DRAM/GMI, including bank masks, channel/rank/chip-select masks, hash controls, harvest enables, chip-select base/mask/config/select registers, column selection, and row/rank mux selection. The pattern is repeated for address decoder instances `0`, `1`, and `2`.
- `MMEA4_SDP_*`: SDP arbitration, final burst limits, per-target priorities, credits, tag reserves, VC credit reserves, and request control.
- `MMEA4_PERFCOUNTER*`, `MMEA4_LATENCY_SAMPLING`: performance counter selection/control and latency sampler filtering fields.
- `MMEA4_EDC*`, `MMEA4_DSM*`: error-detection counters, EDC mode/status, and DSM/error-injection controls for DRAM, GMI, IO, page memories, command memories, and data memories.
- `PCTL0_CTRL`: begins the `mmhub_pctldec0` address block with power-gating/deep-sleep/idle-threshold/ack override fields; the chunk ends mid-next-register.

Dependencies are implicit: consumers need the corresponding register address definitions elsewhere, but this chunk only supplies bit positions and masks. Its integration role is hardware ABI support for register read/modify/write code in the AMDGPU MMHUB stack.

Risks are mostly correctness and maintenance risks: these constants must match the silicon register spec exactly. Many blocks are repetitive, so copy/paste drift between DRAM/GMI/IO or decoder instances would be hard to spot. High-bit masks such as `0x80000000L` also require care in typed expressions, especially when combined with signed `long` promotion. The chunk starts and ends inside the file, so include guards, provenance comments, and complete register coverage are not visible here.

Study notes: client IDs usually map either to one-bit masks or 2-bit group selectors; priority groups are consistently `GROUP0`-`GROUP3`; many address fields are aligned at bit `0xc` with `0xFFFFF000L` masks; perf counters split low/high words; EDC/DSM fields encode many 2-bit counters or injection selectors packed across a 32-bit register.
