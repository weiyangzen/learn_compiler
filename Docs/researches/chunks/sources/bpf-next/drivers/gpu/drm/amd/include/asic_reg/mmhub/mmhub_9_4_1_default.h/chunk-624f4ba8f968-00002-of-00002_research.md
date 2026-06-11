## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h`

Partial header chunk defining reset/default values for AMD MMHUB 9.4.1 hardware registers. It is pure preprocessor data: `#define` constants mapping register-default symbol names to 32-bit hex values. There are no functions, structs, includes, or executable logic visible.

Purpose:
- Provides default register values for MMHUB sub-blocks, likely consumed by AMDGPU register initialization, save/restore, diagnostics, or generated register tooling.
- This chunk covers later address blocks including MMEA decoder instances, power/control blocks, L1/L2 VM/TLB blocks, shared VM aperture/virtualization blocks, and perf counter blocks.

Important symbols/configuration:
- `mmMMEA6_*_DEFAULT` and `mmMMEA7_*_DEFAULT`: duplicated defaults for `mmhub_ea_mmeadec6` and `mmhub_ea_mmeadec7`.
  - DRAM/GMI/IO arbitration and priority defaults: `*_CLI2GRP_MAP*`, `*_GRP2VC_MAP`, `*_LAZY`, `*_CAM_CNTL`, `*_PRI_*`, `*_QUANT_*`.
  - Address normalization/decoding defaults: `ADDRNORM_*`, `ADDRDEC_BANK_CFG`, `ADDRDEC_MISC_CFG`, `ADDRDEC{0,1,2}_*`.
  - SDP, misc, EDC, DSM, clock gating, perf counter defaults.
- `mmPCTL1_*_DEFAULT`: MMHUB power/control defaults for deep sleep, slice control, RENG RAM access, and state-save ranges/exclusion sets.
- `mmVML1_1_*`, `mmVML1PL1_*`, `mmVML1PR1_*`: L1 TLB status/TMZ and L1 perf counter defaults.
- `mmATCL2_1_*`: ATC L2 control/cache/status/power/clock defaults.
- `mmVML2PF1_*`: VM L2 control, dummy/protection fault handling, identity aperture, parity, and clock defaults.
- `mmVML2VC1_*`: VM context controls for contexts 0-15, invalidate engines 0-17, page table base/start/end ranges.
- `mmVMSHAREDPF1_*`, `mmVMSHAREDVC1_*`, `mmVMSHAREDHV1_*`: shared VM aperture, framebuffer, AGP, HBM, XGMI, IOMMU, ATS, VF, MARC, and virtualization defaults.
- Perf counter blocks end the file: `mmATCL2PFCNTR1_*`, `mmATCL2PFCNTL1_*`, `mmVML2PL1_*`, `mmVML2PR1_*`.

Dependencies:
- No visible C dependencies beyond the C preprocessor.
- Symbol names imply pairing with corresponding register offset/mask headers, but those files are not visible in this chunk.
- The final `#endif` indicates this is inside a larger include guard started earlier in the file.

Integration role:
- Acts as an ABI-adjacent hardware contract: driver code can use these constants to compare, initialize, or document expected register reset states.
- The naming convention is generated-style and instance-indexed: block instance suffixes such as `6`, `7`, and `1` distinguish replicated hardware units.
- Values are consumed by code through macro substitution, so correctness depends on exact symbol spelling and value width.

Risks:
- This file is high-risk to hand-edit: most values are opaque hardware constants, and repeated blocks make copy/paste errors hard to spot.
- Many register families are repeated across contexts, engines, slices, and VFs; missing one indexed macro can break generated tables or consumers expecting complete coverage.
- The chunk begins mid-file with a truncated-looking first visible line, `CC_RESERVE0_DEFAULT 0x00000000`, which lacks the visible `#define`; this may simply be because the chunk starts mid-line or mid-definition.
- Incorrect defaults for VM fault, invalidate, address aperture, ATS, or IOMMU registers could affect memory translation, virtualization, page fault behavior, or GPU reset flows.
- No type checking exists for these macros; invalid values only surface through compile-time symbol use or runtime hardware behavior.

Study notes:
- Treat this as generated register metadata, not algorithmic code.
- Read alongside the matching non-default register address/header file to understand offsets and bitfields.
- For review, compare repeated MMEA6/MMEA7 blocks mechanically rather than manually.
- Pay special attention to nonzero defaults such as `VM_L2_CNTL`, `VM_CONTEXT*_CNTL`, `ATC_L2_CNTL`, `ADDRDEC_*`, `CGTT_CLK_CTRL`, and protection fault controls; zero-valued aperture/base/range defaults are common here.
