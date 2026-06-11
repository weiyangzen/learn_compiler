## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`

This chunk is a generated-style AMD DCN 3.2 register offset header. It defines preprocessor constants mapping display hardware register names to numeric offsets plus paired `_BASE_IDX` constants. The visible region covers parts of MPC/MPCC color-management blocks, OPP output-processing blocks, ABM backlight/adaptive brightness blocks, DPG display pattern generator blocks, formatter blocks, output buffers, pipe controls, and pipe CRC registers.

Important symbol groups:

- `regMPCC_OGAM1_*`, `regMPCC_OGAM2_*`, `regMPCC_OGAM3_*`: MPCC output gamma blocks with LUT control/data/index registers, `RAMA`/`RAMB` segmented curve registers, per-channel RGB start/end/offset controls, and gamut remap coefficient registers.
- `regMPCC_MCM0_*` through `regMPCC_MCM3_*`: MPCC multi-color-management blocks, including shaper LUTs, 3D LUT access/control registers, 1D LUT programming registers, RAMA/RAMB region tables, and `MPCC_MCM_MEM_PWR_CTRL`.
- `regMPC_OUT[0-3]_*`: MPC output mux, denorm/clamp, and output CSC coefficient/mode registers.
- `regABM0_*` through `regABM3_*`: adaptive backlight management registers for PWM/user/ambient/current/target levels, ACE controls, luma statistics, histogram bins/results, and master lock.
- `regDPG[0-2]_*`, `regFMT[0-2]_*`, `regOPPBUF[0-1]_*`, `regOPP_PIPE[0-1]_*`, `regOPP_PIPE_CRC[0-1]_*`: OPP-side test pattern, formatter, buffer, pipe, and CRC register offsets.

Dependencies and integration role: this header provides constants consumed by AMDGPU/DC display code that performs MMIO register access through register tables/macros. The numeric offsets are ABI/hardware-contract data: driver logic elsewhere likely combines these offsets with base-index/address-space handling to read/write specific DCN hardware blocks.

Configuration pattern: every visible register has a paired `_BASE_IDX`; most MPC/MPCC/MCM/ABM entries use base index `3`, while OPP-side DPG/FMT/OPPBUF/pipe/CRC entries use base index `2`. Address-block comments document logical hardware block names and relative base addresses, but the macros themselves expose flattened offsets.

Risks: hand-editing this file is high risk because a single wrong hex offset or base index can redirect MMIO to the wrong hardware register. Repeated block patterns make copy/paste drift hard to spot. The chunk starts and ends mid-file, so include guards, generation metadata, and later `FMT2` continuation are not visible here.

Study notes: read these symbols as hardware register names, not functions. The suffix structure encodes instance number and feature area: for example `MPCC_OGAM2_*` is OGAM instance 2, while `MCM3_*` is MCM instance 3. The `RAMA`/`RAMB` sequences and numbered `REGION_0_1` through `REGION_32_33` macros indicate table-style programming of piecewise LUT regions.
