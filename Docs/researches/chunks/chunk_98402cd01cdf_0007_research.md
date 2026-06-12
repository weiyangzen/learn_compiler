# Chunk Research: chunk_98402cd01cdf_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`  
Line range: 15847-17880

## Scope

This chunk is the final slice of the generated AMD DCN 4.2.0 register offset header. It contains C preprocessor `#define` constants mapping symbolic register names to MMIO register offsets, plus companion `<register>_BASE_IDX` constants. There are no functions, structs, enums, conditionals, or executable statements in this range.

The range starts inside the `MPCC_MCM0` block, at the tail of first/second gamut-remap and fast-load definitions. It then covers complete `MPCC_MCM1`, `MPCC_MCM2`, and `MPCC_MCM3` color-management register offset blocks, MPC configuration offsets, HPO HDMI/DP support offsets, ABM offsets for four OPP instances, DPIA microcontroller/glue offsets, and the second HDA/AZ controller/endpoint/stream offset aliases. The final line is the file-closing `#endif`.

## APIs And Exports

The exported surface is macro-only:

- `reg<NAME>` gives the register offset used by AMDGPU/DC register access code.
- `reg<NAME>_BASE_IDX` gives the generated register base-index selector; every visible `_BASE_IDX` in this chunk is `3`.
- `// addressBlock:` and `// base address:` comments group generated register ranges but do not compile into symbols.

Major exported blocks:

- Lines 15847-15897: continuation of `MPCC_MCM0`, including first gamut-remap matrix tail, second gamut-remap coefficient format/mode and A/B matrices, `MPCC_MCM_MEM_PWR_CTRL`, `MPCC_MCM_3DLUT_FAST_LOAD_SELECT`, and `MPCC_MCM_3DLUT_FAST_LOAD_STATUS`.
- Lines 15900-16238: `dce_dc_mpc_mpcc_mcm1_dispdec`, base `0x2c0`, with 169 register offsets from `regMPCC_MCM1_MPCC_MCM_SHAPER_CONTROL` at `0x0503` through `regMPCC_MCM1_MPCC_MCM_3DLUT_FAST_LOAD_STATUS` at `0x05ab`.
- Lines 16242-16580: `dce_dc_mpc_mpcc_mcm2_dispdec`, base `0x580`, same MCM register shape from `0x05b3` through `0x065b`.
- Lines 16584-16923: `dce_dc_mpc_mpcc_mcm3_dispdec`, base `0x840`, same MCM register shape from `0x0663` through `0x070b`.
- Lines 16926-17013: `dce_dc_mpc_mpc_cfg_dispdec`, including MPC clock/reset, CRC, perfmon event control, bypass background, host-read/pending status, four `*_VUPDATE_LOCK_SET*` groups, `HUBP0-3_3DLUT_FL_*`, and `MPC_DWB0_MUX`.
- Lines 17016-17169: HPO HDMI stream, timing block, APG9, VPG9, DME9, link encoder, and FRL encoder offsets.
- Lines 17172-17211: HPO top, DP stream mapper, and `DC_PERFMON23` offsets.
- Lines 17214-17531: `ABM0` through `ABM3` OPP/ABM offsets for PWM backlight, ABM control, luma statistics, histogram bins, result access, and master lock.
- Lines 17534-17601: `DPIA_MU` and `DPIA` offsets for clock/reset per port, TPI status, interrupts, timeout/status, microsecond reference, glue control, and perf counters.
- Lines 17603-17878: HDA/AZ controller, endpoint/root/input endpoint aliases, and AZ stream descriptor offsets for streams 0-7.

## Control Flow

There is no runtime control flow. The order is declarative and generated:

1. Address-block comments introduce a hardware block and nominal base address.
2. Register offset macros define offsets in increasing hardware-register order, with some gaps where registers are absent or outside the generated view.
3. Each offset macro is paired immediately with a `_BASE_IDX` macro.

Runtime behavior is external. Driver code includes this header, selects the correct `reg...` macro for a DCN 4.2.0 ASIC, and passes it to AMD display register helpers for MMIO reads/writes. Bitfield packing and interpretation must come from companion `*_sh_mask.h` headers and hardware logic.

## State Model

The macros describe hardware-visible register locations rather than software-owned state.

The MPCC MCM blocks expose the location of multi-plane compositor color-management state: shaper LUT control/data and RAM A/B region tables, 3D LUT index/data/read-write controls, 1D LUT control/data/RAM A/B region tables, first and second gamut-remap coefficient format/mode and matrix coefficient registers, memory power control, and 3D LUT fast-load status/select registers. Instances 1-3 are complete in this chunk; instance 0 is only the tail.

The MPC configuration block exposes global MPC state locations for clocks, reset, CRC capture/results, pending status, vertical-update lock sets for up to four groups, per-HUBP 3D LUT fast-load config/bias-scale, and display writeback muxing.

The HPO HDMI/DP blocks expose output pipeline state locations: stream encoder clock/input/audio controls, timing block packet/ACR/VBI/generic packet/metadata/CRC/encryption controls, APG/VPG generic packet and ISRC controls, DME memory/control, link clock/control, FRL config/status/memory control, HPO top clock/control, DP stream mapper controls, and HPO perfmon counters.

The ABM blocks expose adaptive backlight state locations for four OPP instances: PWM ambient/user/target/current/final/minimum levels, ABM enable/control and update rate, ACE/PWL controls, luma statistics, histogram shift/index/result registers, and backlight master lock.

The DPIA block exposes USB-C/DisplayPort-in-USB4 style interface state locations for the DPIA microcontroller block: port clock/reset controls for ports 0-3, per-port TPI status, interrupt status/control/ack, timeout/status, timing reference, aggregate port status, glue control, and indexed perf counters.

The HDA/AZ block exposes HD-audio controller state locations: global capability/version/control/status, payload capability, interrupt control/status, wall clock, stream synchronization, CORB/RIRB DMA/control/status/size, immediate command/response interfaces, DMA position base, endpoint/root aliases, and output stream descriptors for streams 0-7.

## Dependencies

This chunk has no local include dependencies inside the line range. Its practical dependencies are external:

- The top of `dcn_4_2_0_offset.h` provides the include guard opened before this slice and closed by line 17880.
- Companion DCN 4.2.0 shift/mask headers are required to know field positions, masks, enum widths, and side-effect fields for these offsets.
- AMDGPU/DC register access helpers consume these `reg...` and `_BASE_IDX` macros to form MMIO operations.
- Generated hardware register metadata is the source of truth for the `addressBlock` grouping and base-index values.
- Other generated offset headers for neighboring DCN revisions may contain similar names, but offsets are ASIC-generation-specific.

## Risks And Fragility

- Boundary incompleteness: line 15847 starts mid-`MPCC_MCM0`; the block comment, base address, and earlier shaper/3DLUT/1DLUT/gamut-remap offsets for instance 0 are in the previous chunk.
- The MPCC MCM instance blocks are highly repetitive. A consumer or script that substitutes instance numbers manually can silently target the wrong register range: MCM1 starts at `0x0503`, MCM2 at `0x05b3`, and MCM3 at `0x0663`.
- Many HDA/AZ symbolic names intentionally alias the same offset. For example capability/version fields share `0x4b7000`, payload capability aliases share `0x4b7001`, CORB/RIRB subregister names share offsets, endpoint/root immediate-command aliases share `0x4b7018`, and each AZ stream has `FIFO_SIZE` and `FORMAT` at the same offset.
- Base addresses in comments are not used directly by C code in this header. Consumers should rely on the generated `reg...` offset and `_BASE_IDX` pair expected by the AMD register framework rather than recomputing offsets from comments.
- This header encodes offsets only. It does not say whether registers are read-only, write-only, write-one-to-clear, indexed-data windows, latched status, or timing-sensitive.
- Several blocks include indexed data paths (`*_LUT_INDEX`/`*_LUT_DATA`, `VPG_GENERIC_PACKET_ACCESS_CTRL`/`DATA`, `DPIA_PERF_COUNT_INDEX`/`DATA_LO`). Incorrect access ordering in consumers would not be caught by this header.
- The final `#endif` means this is the terminal chunk of the file. Any missing closing structure would be a whole-file generation issue, not something recoverable in a later chunk.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `dce_dc_mpc_mpcc_mcm0_dispdec` is outside this range. This chunk only sees `MPCC_MCM0` from `regMPCC_MCM0_MPC_MCM_FIRST_GAMUT_REMAP_C23_C24_A_BASE_IDX` onward.
- Previous chunk: file prologue, include guard name, license/provenance comments, and earlier register blocks are not visible here.
- Companion files: field masks/shifts for all visible offsets must be resolved in the matching DCN 4.2.0 `*_sh_mask.h` headers.
- External driver code: exact call sites that use these offsets, and the register-helper semantics for `_BASE_IDX == 3`, are not visible in this chunk.
- Hardware documentation: reset values, access permissions, enum meanings, side effects, and timing constraints for MPCC MCM LUTs, ABM statistics, DPIA interrupts, HPO HDMI packet controls, and HDA/AZ command rings are not represented by offset macros.
