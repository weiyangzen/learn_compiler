## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`

This is a generated-style AMD DCN 4.2.0 register offset header. It provides preprocessor constants mapping hardware register names to numeric offsets or indirect-index values for display/audio blocks. The visible chunk contains no functions or types, only `#define` constants guarded by `_dcn_4_2_0_OFFSET_HEADER`.

Important symbol patterns:
- `reg...` constants describe direct MMIO-style register offsets, usually paired with `reg..._BASE_IDX`.
- `ix...` constants describe indirect register indices/debug selectors.
- `*_BASE_IDX` values are significant routing metadata. Visible values include `0`, `1`, and `2`; several registers reuse the same offset with different base indices or alias names.
- Address blocks are grouped by comments, e.g. `dce_dc_hda_azcontroller_azdec`, `dc_perfmon_dc_perfmondebugind`, `dce_dc_dccg_dccg_dispdec`, and many DP/DIG/AUX/Azalia/DSC/DPIA debug blocks.

Major visible hardware areas:
- Azalia/HDA controller, streams, endpoints, codec verb/index spaces, CRC/status, sink/audio descriptors.
- DisplayPort debug, FE, refclk, AUX, link encoder, DPHY/SYM32, stream encoder, DPIA port/ML/AUX debug.
- DIG, HDMI stream/link/FRL encoder debug.
- DCCG clocking and DTO control registers, including pixel-rate, display/audio clocks, gate-disable controls, soft reset, vsync latch/counter registers.
- Perfmon, MCIF writeback, hubbub, ODM, RBBMIF, IHC, DMU, DCPG, DSC/DSCC debug blocks.

Dependencies are implicit: this header is meant to be included by AMDGPU/DC display code and companion register mask/shift headers. It has no local includes and depends on consumers interpreting the macro naming convention correctly. The constants likely feed register access macros elsewhere that combine offset plus base index to read/write the correct hardware instance.

Integration role is ABI/binary-tooling-relevant because these values are hardware contract data. A wrong offset, alias, or base index can make the driver touch the wrong display/audio register. Repeated endpoint and stream blocks are intentionally patterned, so consumers may build tables from these names or include them in ASIC-specific register lists.

Risks and study notes:
- Treat this as generated hardware metadata; manual edits are high risk.
- Duplicate numeric offsets are not necessarily bugs: examples include FIFO size/format sharing offsets and alias registers with different names.
- `BASE_IDX` must be preserved with the offset; using only the hex value can select the wrong register aperture.
- The chunk is partial: it starts at file byte 0 and ends mid `azinputendpoint_f2codecind` definitions, so the final include guard closure and later register blocks are not visible here.
- For studying usage, search consumers by macro prefix such as `regDCCG_`, `regAZSTREAM`, `ixAZALIA_F2_`, or `ixDP_LINK_ENC0_` rather than by this whole generated filename.
