## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`

**Purpose:** This is an AMDGPU DCN 3.6.0 ASIC register offset header. It maps hardware register symbolic names to numeric register offsets and companion `_BASE_IDX` values used by AMD display driver register access macros.

**Important symbols/configuration:** The file is entirely preprocessor definitions guarded by `_dcn_3_6_0_OFFSET_HEADER`. Visible register groups include HDA/Azalia audio controller and endpoints, DCCG display clock generator, DMU/DMCUB control and mailbox registers, display writeback (`DWB`, `MCIF_WB`), MMHUBBUB/DCHUBBUB memory and arbitration registers, VM context/page-table registers, HUBP/HUBPREQ/HUBPRET surface fetch registers, cursor registers, and repeated `DC_PERFMONn_*` blocks. Each register has a `regNAME` offset and `regNAME_BASE_IDX`, commonly `2`, with some HDA and DCCG entries using `0`, `1`, or `3`.

**Dependencies:** No includes or executable code are visible. The dependency is structural: other AMDGPU DC/DCN source files include this header and pair these offsets with matching mask/shift headers and register access helpers. Correctness depends on the hardware register database that generated these constants.

**Integration role:** This header is ABI/binary-tooling relevant because these constants define the exact MMIO/register-address interface the driver uses for DCN 3.6.0 hardware. Higher-level driver code should refer to symbolic names such as `regDMCUB_CNTL`, `regDCHUBBUB_ARB_*`, or `regHUBP0_DCSURF_*` instead of hard-coded offsets.

**Risks:** The main risk is silent hardware misprogramming if an offset or base index is wrong, copied from the wrong ASIC generation, or paired with mismatched masks/shifts. Some aliases intentionally share offsets, for example multiple Azalia command/data/index definitions at the same address, so duplicate values are not necessarily errors. The chunk ends mid-definition at `regHUBP1_HUBP_MEASURE_WIN_CTRL_DCFCLK`, so this is only a partial view.

**Study notes:** Read this as generated register metadata, not hand-written logic. Useful patterns are the address-block comments, repeated per-instance layouts (`HUBP0`, `HUBP1`, streams/endpoints, perfmon blocks), and the distinction between the register offset and `_BASE_IDX`. For debugging display bring-up, DMCUB, clocking, VM faults, audio, writeback, and hub arbitration, these symbols provide the source names needed to trace register reads/writes in AMDGPU DCN code.
