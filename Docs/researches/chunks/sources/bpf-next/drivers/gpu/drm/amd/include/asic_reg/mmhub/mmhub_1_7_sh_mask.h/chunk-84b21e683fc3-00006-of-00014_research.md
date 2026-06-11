## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register field mask/shift header for MMHUB 1.7, specifically covering parts of the MMEA0 and beginning of MMEA1 register blocks. It defines preprocessor constants only: no functions, structs, includes, or executable logic are visible.

Important symbols are organized by register comment headers such as `MMEA0_ADDRDEC_BANK_CFG`, `MMEA0_SDP_ARB_FINAL`, `MMEA0_ERR_STATUS`, and `MMEA1_DRAM_RD_CLI2GRP_MAP0`. Each field normally has paired macros:

- `...__FIELD__SHIFT`: bit offset within a 32-bit register.
- `...__FIELD_MASK`: bit mask for extracting or setting that field.

The visible MMEA0 coverage includes address normalization/decoding, DRAM/GMI channel configuration, chip-select base/mask/config/select registers, IO client-to-group mapping, priority/urgency/quantum controls, SDP arbitration and credit controls, latency sampling, performance counters, EDC counters/modes, DSM/error-injection controls, clock gating controls, error status, and miscellaneous arbitration/link-manager controls. MMEA1 begins with a new `addressBlock: mmhub_ea_mmeadec1` and repeats similar DRAM/GMI read/write client grouping and arbitration/priority configuration patterns.

Dependencies are implicit: downstream AMDGPU code can include this header with register-offset headers and helper macros to construct MMIO register values. The file itself depends only on the C preprocessor. The `L` suffix on constants makes many masks `long` constants, which is typical for these generated ASIC headers.

Integration role: this header is ABI/binary-tooling-relevant because the masks and shifts encode hardware register layout. Any driver code programming MMHUB arbitration, memory address decoding, performance counters, EDC/error handling, or clock gating relies on these constants matching the silicon spec exactly.

Risks and gotchas:

- Manual edits are high risk; one incorrect mask or shift can silently program the wrong hardware bits.
- Many registers are repetitive across `ADDRDEC0/1/2`, `CS01/CS23`, DRAM/GMI, read/write, and MMEA0/MMEA1, so copy/paste mistakes are hard to spot visually.
- Some comment headers have no field macros in this chunk, such as `MMEA0_ADDRNORMDRAM_GLOBAL_CNTL`, `MMEA0_ADDRNORMGMI_GLOBAL_CNTL`, `MMEA0_DSM_CNTLB`, and `MMEA0_DSM_CNTL2B`; the chunk alone does not show whether these are intentionally empty or defined elsewhere.
- The chunk starts and ends mid-file, so include guards, license text, earlier MMEA0 definitions, later MMEA1 definitions, and any register address definitions are not visible here.

Study notes: read macro names as `BLOCK_REGISTER__FIELD_{SHIFT,MASK}`. For setting a field, consumers typically clear with `~MASK`, then OR `(value << SHIFT) & MASK`. The main conceptual areas are memory address decoding, request grouping/prioritization, arbitration limits, virtual-channel credits, performance/error counters, and hardware error injection/status handling.
