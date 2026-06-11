## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB 9.1 register bitfield mask/shift header. It defines preprocessor constants for programming and decoding MMHUB registers, mainly for `MMEA1`, `PCTL`, L1 TLB, and VM L2 SAW blocks. The visible content is declarative: no functions, structs, runtime logic, or includes appear in this chunk.

Important symbol patterns:

- `*_SHIFT` constants give the bit offset for a field.
- `*_MASK` constants give the field mask, usually with `L` suffix.
- Register groups are marked by comments such as `//MMEA1_DRAM_RD_CLI2GRP_MAP1` and address block comments such as `// addressBlock: mmhub_pctldec`.
- Repeated map registers encode multiple packed fields in one 32-bit register, e.g. client IDs `CID0` through `CID31` mapped to 2-bit group fields across `*_CLI2GRP_MAP0/1`.
- Priority/arbitration registers define group-level coefficients, aging, urgency modes, quantum thresholds, burst limits, and virtual-channel mapping for DRAM and IO paths.
- Address normalization/decoder definitions cover base/limit ranges, interleave configuration, hash controls, chip-select base/mask/config/select fields, and DRAM row/column/bank selection.
- Reliability/debug fields include EDC counters and modes, DSM irritator/error-injection controls, parity/status bits, performance counters, and latency sampling.
- Power/control blocks include `PCTL_*` deep sleep, register save ranges, RENG RAM execution, critical register locks, and idle thresholds.
- VM/L1/L2 entries include L1 TLB busy/parity status, L1 perf counter config/result registers, and VM L2 SAW cache/invalidation control fields.

Dependencies and integration role:

- This header is intended to be consumed by AMDGPU driver code together with corresponding register-address headers. Code likely combines these masks/shifts with MMIO read/write helpers, but that usage is not visible here.
- The naming convention embeds hardware block, register, field, and mask/shift semantics, making it ABI-like hardware interface data rather than ordinary application logic.
- It is relevant to binary/tooling work because these constants must match the hardware register layout exactly; generated register headers often form the source of truth for driver MMIO encoding.

Risks and study notes:

- The chunk starts mid-file with a dangling `00L`, so earlier context is missing and the first visible token is incomplete.
- Manual edits are high risk: a one-bit shift or mask error would silently program the wrong hardware field.
- Many registers are duplicated across read/write, DRAM/IO, address decoder instances `0/1`, and PCTL instances `0/1/2`; duplication helps hardware clarity but makes review error-prone.
- Several masks cover high bits such as `0x80000000L`; consumers should use unsigned-width-safe operations where relevant.
- Empty/comment-only register markers such as `//MMEA1_DSM_CNTLB` and `//MMEA1_DSM_CNTL2B` indicate registers or blocks with no visible fields in this slice, not necessarily absence in the full file.
- For study, read this as a hardware register schema: identify the register comment, then pair each field’s `__SHIFT` and `_MASK` to construct or extract the packed value.
