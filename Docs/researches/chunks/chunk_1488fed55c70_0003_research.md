# Chunk Research: chunk_1488fed55c70_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_d.h`
Line range: 6046-7658

## Scope and Role

This chunk is the final slice of the AMD DCE 11.0 register-address header. It contains only C preprocessor constants and the closing include guard for `DCE_11_0_D_H`; there are no functions, structs, enums, runtime branches, or storage definitions in this range.

The visible macros map symbolic register names to MMIO or indexed-register offsets for legacy VGA/CRT state, display PLL and physical-layer controls, DMIF/DPG arbitration, Azalia/HD-audio blocks, blending, writeback/conversion, display controller front-end support, hot-plug/I2C/display interrupts, virtual pipe timing, and XDMA master/slave paths. This header is an address namespace consumed by AMDGPU display code and by companion bitfield headers that define masks and shifts for the same registers.

## Visible API Surface

- Legacy VGA and indexed VGA state is exposed through `ixCRT*`, `ixGRA*`, `ixATTR*`, `mmGRPH8_IDX`, `mmGRPH8_DATA`, `mmATTRX`, `mmATTRDW`, `mmATTRDR`, and `mmVGA_*` constants. Several access aliases deliberately share one address, such as `mmATTRX`, `mmATTRDW`, and `mmATTRDR` at `0xf0`, or `mmGRPH8_IDX` and `mmGRPH8_DATA` at `0xf3`.
- Per-pipe VGA control aliases `mmD1VGA_CONTROL` through `mmD6VGA_CONTROL` provide display-pipe-specific VGA routing/control offsets.
- Display PHY and PLL registers are represented by generic names such as `mmPLL_REF_DIV`, `mmPLL_FB_DIV`, `mmPLL_POST_DIV`, `mmPLL_CNTL`, `mmDISPPLL_BG_CNTL`, and `mmPPLL_*`, plus explicit `mmBPHYC_PLL0_*`, `mmBPHYC_PLL1_*`, and `mmBPHYC_PLL2_*` aliases.
- UNIPHY transmitter and PHY-lane programming is exposed by `mmUNIPHY_*` generic macros and `mmBPHYC_UNIPHY0_*` through `mmBPHYC_UNIPHY8_*` instance macros. The visible set covers TX controls, power, PLL feedback/control/spread-spectrum, synchronization, analog BIST, TMDS/DP-related `TMDP_REG*`, test-pattern generator, seed, and debug registers.
- DMIF/DPG pipe arbitration macros include generic `mmDPG_*` offsets and pipe-group aliases `mmDMIF_PG0_*` through `mmDMIF_PG5_*`. The covered state includes arbitration controls, watermark masks, urgency, DPM, stutter, NB P-state change, repeater programming, debug registers, pre-processing check control, and test debug index/data.
- Virtual DPG registers are split into `mmDPGV0_*` and `mmDPGV1_*`, followed by indexed debug selectors `ixDPGV*`. These define the virtual display pipe arbitration/debug surface separately from the six regular DMIF pipe groups.
- Azalia/HD-audio register space appears in three forms: indexed codec-node selectors (`ixAZALIA_F2_*`), direct MMIO controller/function registers (`mmAZALIA_*`, `mmAZALIA_F0_*`, `mmAZROOT_*`, `mmAZENDPOINT_*`), and replicated stream/endpoint aliases (`mmAZF0STREAM*`, `mmAZF0ENDPOINT*`, `mmAZF0INPUTENDPOINT*`).
- Generic HD-audio controller registers without the `AZALIA_` prefix include `mmGLOBAL_CAPABILITIES`, `mmGLOBAL_CONTROL`, `mmINTERRUPT_CONTROL`, CORB/RIRB registers, immediate command/response registers, DMA-position registers, and stream descriptor registers. These names collide with a generic-looking namespace and rely on include context to avoid ambiguity.
- Blend stage register macros include six physical instances `mmBLND0_*` through `mmBLND5_*` and a generic `mmBLND_*` alias for control, update, underflow interrupt, vertical update lock, update status, debug, and test-debug access.
- Writeback and color conversion state appears as `mmWB_*` and `mmCNV_*`, covering enable/configuration, conversion mode/window/source size, CSC matrix coefficients, rounding offsets, clamps, CRC test outputs, debug controls, soft reset, and converter test debug index/data.
- Display front-end macros include six `mmDCFE0_*` through `mmDCFE5_*` instances for clock control, soft reset, debug config, memory power control/status, and misc state, plus a virtual/front-end video group `mmDCFEV_*` with DMIFV and memory-power controls.
- Display common control includes HPD interrupt/control/fast-train/toggle-filter registers for HPD0-HPD5, DCO scratch/memory/clock/reset/power-management/test-debug registers, display interrupt status continuation registers, DP debug, DIG soft resets, DC I2C/DDC registers, and generic I2C registers.
- Virtual blender and virtual CRTC timing macros include `mmBLNDV_*` and `mmCRTCV_*`. `mmCRTCV_*` covers timing totals/sync/blanking, count/status/snapshot, stereo, update locks, in-band MVP controls, colors, vertical interrupt positions, CRC windows/data, static-screen control, GSL, 3D structure, and test-debug registers.
- XDMA register macros cover global XDMA state, power/debug/status, master configuration, six replicated master pipes, slave global controls, and six slave channels. Pipe/channel aliases follow regular strides: master pipe aliases use `0x400`, `0x410`, ... `0x450`, while slave channels use `0x470`, `0x478`, ... `0x498`.

## Control Flow and Preprocessor Behavior

- Runtime control flow is absent. This chunk contributes compile-time integer constants that become operands to register access macros or table initializers elsewhere in the driver.
- The only visible preprocessor control-flow action is the final `#endif /* DCE_11_0_D_H */`, closing an include guard that begins in an earlier chunk.
- Many register families use a two-level addressing idiom: a generic macro names the first instance, and instance-specific macros name each physical pipe/link/channel. Consumers can either program fixed register names or construct per-instance register tables.
- Several blocks intentionally define multiple semantic names to the same offset. Examples include index/data aliases, read/write views of a shared register, packed subregister names, and direct aliases for instance zero. These duplicate values are part of the hardware ABI, not duplicate code.
- Indexed `ix*` names define secondary selector values used through an index/data register pair, while `mm*` names define direct MMIO register offsets. Mixing these access paths would be a caller bug; the header itself does not enforce the distinction.

## State Model

- The state represented by this chunk is hardware state, not software-owned state. Each macro is a stable numeric address for a register or indexed subregister in the DCE 11.0 display/audio/XDMA register map.
- Repeated display-pipe register banks use consistent base offsets: regular display pipes appear at `0x1bxx`, `0x1dxx`, `0x1fxx`, `0x41xx`, `0x43xx`, and `0x45xx` for pipe-like instances, matching visible DMIF, BLND, and DCFE patterns.
- BPHYC PLL state has three PLL instances in the `0x1700`, `0x172a`, and `0x1754` neighborhoods. Generic PLL macros alias PLL0, while `mmBPHYC_PLL1_*` and `mmBPHYC_PLL2_*` expose the shifted instances.
- BPHYC UNIPHY state has nine visible instances. UNIPHY0 starts at `0x48c0`, UNIPHY1 at `0x48e0`, UNIPHY2 at `0x4900`, UNIPHY3 at `0x4920`, UNIPHY4 at `0x4940`, UNIPHY5 at `0x4960`, UNIPHY6 at `0x4980`, UNIPHY7 at `0x49c0`, and UNIPHY8 at `0x49e0`, with a mostly regular per-register offset layout.
- Azalia state spans direct controller registers, F0 codec-function registers, F2 indexed codec verbs, output/input stream descriptor state, endpoint data windows, CRC controls, GTC offsets, sink/audio-descriptor metadata, and power/clock-gating controls.
- Virtual display state is grouped under `DPGV`, `DCFEV`, `BLNDV`, and `CRTCV`, indicating separate register windows for virtual or video-oriented display paths alongside the six regular pipes.
- XDMA state is split into global interface/power/debug registers, master-side memory/remote-surface/channel-start/cache/performance state, and slave-side urgent/latency/remote-address/channel state.

## Dependencies and Integration Points

- This header depends on consumers including it in a DCE 11.0 ASIC register context. It does not include helper headers in this chunk, but the symbolic names are normally paired with generated shift/mask headers for field-level programming.
- Register access depends on AMDGPU/DRM display helpers that interpret `mm*` values as MMIO offsets and `ix*` values as indexed-register selectors. The visible chunk does not define the read/write macros.
- The address families align with hardware blocks managed elsewhere: VGA disable/routing code, clock/PLL programming, PHY/UNIPHY link training, DMIF watermarks and power management, HD-audio/HDMI/DP audio setup, HPD interrupt handling, I2C/DDC/EDID access, CRTC timing programming, blending/writeback/conversion, and XDMA transport.
- The replicated instance macros are likely consumed by register tables in display resource code. The generic aliases provide compatibility for code paths that operate on instance zero or manually add offsets.
- Because this is the tail of the file, the include guard closure depends on earlier chunks for the opening guard, file banner, and earlier register families.

## Risks and Invariants

- Numeric correctness is the main invariant. A single wrong hex literal silently redirects register access to the wrong hardware register and can cause display bring-up failures, audio failures, hangs, bad power management, or misleading debug reads.
- Duplicate offsets are intentional in several places. Deduplication or automated "cleanup" based only on value equality would break semantic access names such as read/write aliases, index/data windows, and instance-zero aliases.
- Generic macros often alias instance zero. Code that assumes a generic macro applies to every instance must still use the explicit per-instance macro or a validated offset table for nonzero pipes.
- `ix*` indexed selector constants and `mm*` MMIO constants are interleaved. Callers must preserve the access method; using an indexed selector as an MMIO offset, or an MMIO offset through an index/data window, would target unrelated state.
- The chunk includes broad names such as `mmGLOBAL_CONTROL`, `mmINTERRUPT_STATUS`, and `mmDMA_POSITION_LOWER_BASE_ADDRESS`. These can be ambiguous across hardware blocks if included with other generated register headers or if names are copied without context.
- Address strides are regular in many blocks but not universal. For example, UNIPHY7/8 and audio stream registers use different high address neighborhoods than earlier instances. Deriving addresses arithmetically without consulting these macros risks off-by-bank errors.
- Some macros expose debug/test registers and power/reset controls. Incorrect use can perturb hardware state rather than only observing it.
- The file ends at line 7658. Any generated merger must retain this closing include guard exactly once when synthesizing whole-file context from chunks.

## Unresolved Cross-Chunk References

- The opening include guard, copyright/license header, and earlier address definitions are outside this chunk.
- Companion field definitions, if present in adjacent generated headers such as shift/mask files, are not visible here; this chunk only supplies register offsets.
- The functions and register tables that consume these macros are outside this file. Cross-reference is needed to determine which DCE 11.0 display, audio, HPD/I2C, and XDMA paths actually use each visible constant.
- Earlier chunks likely define the regular CRTC, DCP, SCL, LB, DMIF, and related DCE register families that pair with the virtual and common blocks visible here.
- Hardware access semantics for `mmAZROOT_*`, `mmAZENDPOINT_*`, `ixAZALIA_*`, `mmGRPH8_*`, and other index/data pairs require caller-side context not present in this header.
