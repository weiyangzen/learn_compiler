## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB 4.2.0 register bitfield mask header. It defines `#define` constants for register field shifts and masks, used by C driver code to compose, extract, and validate MMHUB/MMVM/ATC register values without hard-coded bit arithmetic at call sites.

Important symbols are organized by register comments and address blocks. The first visible group covers `MMVM_CONTEXT13/14/15_PAGE_TABLE_BASE_ADDR_*`, then `MMVM_CONTEXT0..15_PAGE_TABLE_START_ADDR_*` and `END_ADDR_*`. These expose low 32-bit logical page number fields with full `0xFFFFFFFFL` masks and high 13-bit fields with `0x00001FFFL` masks. This strongly suggests users must split page-table base/start/end addresses across paired LO32/HI32 registers and avoid writing high bits outside the documented 13-bit range.

The `MMVM_L2*_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` families define repeated per-context cache fragment fields: `L2_CACHE_SMALLK_FRAGMENT_SIZE`, `L2_CACHE_BIGK_FRAGMENT_SIZE`, and `BANK_SELECT`. These are duplicated for context 0 through 15 plus a non-context-specific register, all with the same shifts and masks. The repetition is ABI-relevant for low-level tooling because register programming must preserve per-context naming and exact bit layout.

The `mmhub_mmutcl2_mmvmsharedvfdec` and `mmhub_mmutcl2_mmvmsharedhvdec` blocks expose virtualization, PCIe, MMIO, DRAM aperture, XGMI, and GPUIOV controls. Notable registers include `MMVM_PCIE_ATS_CNTL` for ATS enable/STU fields, `MMMC_SHARED_VIRT_RESET_REQ` for VF/PF reset request bits, `MMMC_VM_XGMI_GPUIOV_ENABLE` for VF0-VF7/PF enables, and address range masks for cacheable DRAM, local sysmem, and LPDDR apertures.

The `mmhub_mmutcl2_mmatcl2dec` block defines ATC L2 translation/cache controls. Key registers include `MM_ATC_L2_CNTL`, `MM_ATC_L2_CNTL2` through `CNTL5`, `MM_ATC_L2_CACHE_DATA0..2`, `MM_ATC_L2_STATUS`, and clock/power-related controls such as `MM_ATC_L2_MISC_CG` and `MM_ATC_L2_CGTT_CLK_CTRL`. These constants are likely consumed by MMHUB init, tuning, debug, or suspend/resume paths that need exact register field encodings.

Dependencies are purely preprocessor-level: this chunk declares constants and contains no functions, structs, includes, or runtime logic. It depends on surrounding header context for include guards, register address definitions, and consumers that pair these `_SHIFT`/`_MASK` names with register offsets.

Integration role: this file is a hardware contract layer between AMDGPU driver code and MMHUB 4.2.0 silicon registers. Any compiler, static analysis, binding generator, or binary-tooling study should treat these macros as source-of-truth bitfield metadata, not behavior.

Risks: the file is highly repetitive and generated-looking, so copy/paste or generator errors would be hard to catch visually. All constants use `L`-suffixed masks; consumers should ensure correct integer width/sign behavior when combining with 32-bit register values. Partial writes must preserve unrelated bits outside masks, especially in control registers with sparse high-bit fields like `ATC_ENABLE`, `ENABLE_PF`, and clock-gating disable/override bits.

Study notes: focus on naming convention: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. For address registers, study LO32/HI32 pairing and high-field width limits. For contexted registers, compare context 0-15 definitions mechanically because semantic differences are not visible in this chunk.
