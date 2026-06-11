## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB register bitfield header. It defines `#define` constants for register field shifts and masks, primarily for MMHUB MMEA2 and MMEA3 address-decoder/arbitration blocks. The symbols are not executable logic; they are compile-time ABI-facing register layout definitions used by C driver code to compose, mask, extract, and update MMIO register values.

Important symbol groups visible here:

- `MMEA2_*`: late part of the `mmhub_ea_mmeadec2` block, covering IO priority urgency masking, read/write priority quantization, SDP arbitration, credit/tag reserves, request control, misc controls, latency sampling, perf counters, EDC status/counting, error injection controls, clock gating, error status, and address-decoder selection.
- `MMEA3_*`: beginning of `addressBlock: mmhub_ea_mmeadec3`, covering DRAM/GMI read/write client-to-group maps, group-to-VC maps, lazy request accumulation, CAM controls, page burst limits, priority aging/queuing/fixed/urgency controls, urgency masking, address normalization ranges, DRAM/GMI hole controls, NP2 channel config, address decoder bank/misc/harvest config, and repeated chip-select address decode layouts for `ADDRDEC0`, `ADDRDEC1`, and the start of `ADDRDEC2`.
- Naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the field mask. Most registers are 32-bit, with masks using `L` suffix constants.

Dependencies and integration role: this header is consumed by AMD DRM driver code together with matching register offset headers. Code that programs MMHUB must combine these masks/shifts with register addresses, usually through helper macros or direct bit operations. These definitions are hardware contract data: correctness depends on matching the exact MMHUB 1.7 ASIC register specification.

Risks and correctness concerns:

- The chunk begins in the middle of a prior definition (`O_WR_PRI_URGENCY_MASKING__CID31_MASK__SHIFT`) and ends mid-definition (`MMEA3_ADDRDEC2_BASE_ADDR_SECCS1...`), so file-level guards, includes, and full register coverage are not visible.
- Any typo in a shift or mask silently corrupts hardware programming. Repeated patterns reduce readability but also make copy/paste mistakes hard to spot.
- Fields using full high bits such as `0x80000000L`, `0xF0000000L`, and `0xFFFFFFFEL` should be handled with unsigned-width care in consumers to avoid sign-extension or signed-comparison surprises.
- Empty comment markers such as `//MMEA2_DSM_CNTLB` and `//MMEA2_DSM_CNTL2B` indicate registers with no visible fields in this chunk, or omitted/generated empty definitions; consumers must not assume field availability from the comment alone.
- Many MMEA3 sections duplicate layouts across DRAM/GMI, read/write, CS01/CS23, and ADDRDEC instances. Consumers should prefer existing helper macros or table-driven programming if present elsewhere, rather than hand-encoding parallel register writes.

Study notes: read this as a register schema, not normal C logic. The key concepts are client IDs (`CID0..CID31`) mapped into priority groups, groups mapped into virtual channels (`VC0..VC7`), arbitration/priority knobs for DRAM/GMI/IO paths, and address normalization/decoding fields that describe memory range routing and chip-select geometry. For debugging MMHUB behavior, these masks are the authoritative local names to search for in driver initialization, power-management, RAS/EDC, and performance counter code.
