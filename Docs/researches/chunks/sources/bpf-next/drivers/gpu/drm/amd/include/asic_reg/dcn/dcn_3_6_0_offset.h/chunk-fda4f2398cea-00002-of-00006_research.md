## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`

Partial generated-style AMD DCN 3.6 register offset header. This chunk defines preprocessor constants mapping display hardware register names to numeric offsets, plus paired `_BASE_IDX` constants, almost always `2`. It contains no executable logic, types, functions, or includes in the visible portion.

Important symbols are grouped by `addressBlock` comments. The visible chunk covers HUBP/HUBPREQ/HUBPRET/CURSOR/DC_PERFMON blocks for instances 1-3, then DPP pipeline blocks for instances 0-3. Register groups include surface address/pitch/control and flip registers, VM/TLB/aperture registers, TTU/QoS timing controls, cursor surface and DMDATA registers, perf monitor counters, CNVC color conversion registers, DSCL scaler registers, CM color management/gamma/CSC registers, and DPP top control/reset/CRC host-read registers.

The naming pattern is the key integration contract: consumers can select per-instance registers by macro name such as `regHUBPREQ2_DCSURF_PRIMARY_SURFACE_ADDRESS` or `regCM3_CM_GAMCOR_LUT_DATA`. The paired `*_BASE_IDX` macros likely feed register-access helpers that need both an offset and a base-address table index. Address block comments expose hardware block base addresses, but the actual macro values are offset constants like `0x07c2`, not the comment base values.

Dependencies are implicit: this header is meant to be included by AMDGPU DC/DCN driver code and register-list macros, especially code that programs display pipes, cursor planes, memory fetch, scaling, color conversion, gamma correction, CRC, and performance counters. No visible dependency declarations exist in this chunk.

Risks are mostly data integrity risks. A wrong offset or instance suffix would compile cleanly but program the wrong hardware register. The repeated blocks are highly regular but not perfectly contiguous, so manual edits are risky. The visible chunk also begins and ends mid-file, so any include guards, generation metadata, or trailing macro completeness cannot be assessed here.

Study notes: treat this as hardware ABI data, not ordinary hand-written C. Compare instance blocks by pattern when debugging: HUBPREQ1/2/3 and CM0/1/2/3 repeat the same functional register set with shifted offsets. For field meanings, this file is insufficient; pair these offsets with corresponding mask/shift headers and the driver code that uses the `reg*` names.
