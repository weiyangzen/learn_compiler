## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`

Partial auto-generated register-offset header for AMD DCN 3.1.2 display hardware. This chunk is pure data: `#define` MMIO offsets plus `*_BASE_IDX` tags, grouped by `addressBlock` comments and base addresses. There is no executable logic here; its purpose is to give the DRM AMD display code stable symbolic names for hardware register programming.

Important symbol groups visible in this chunk:
- `regDP2_*`, `regDP3_*`, `regDP4_*`: DisplayPort stream/link blocks. Registers cover link control, pixel format, MSA timing/colorimetry, DPHY training/scrambling/CRC, secondary packet framing/audio timestamps, MSE, DSC enablement, ALPM, and GSP packet controls.
- `regDIG2_*`, `regDIG3_*`, `regDIG4_*`: digital encoder blocks for HDMI/TMDS/DIG frontend/backend control, test/clock patterns, ACR/audio packetization, infoframes, generic packets, TMDS control characters, and force-disable/version registers.
- `regAFMT0_*` through `regAFMT4_*`: audio formatter blocks for HDMI/DP audio packets, IEC 60958 payload words, CRC, audio source control, and memory power.
- `regDME*_*` and `regVPG*_*`: metadata / packet-generation plumbing. `VPG` exposes generic packet and ISRC/MPEG info access; `DME` is minimal here with control and memory-control only.
- `regDP_AUX0_*` through `regDP_AUX4_*`: AUX channel engines for DP sideband traffic, including SW/LS status/data, arbitration, interrupts, DPHY TX/RX control, GTC sync, and PHY wake.
- `regDC_I2C_*`, `regDIO_*`, `regDCIO_*`, `regDC_GPIO_*`: shared display I/O plumbing for DDC/I2C, link routing, scratch/debug, clocks/power, GPIO/pad control, HPD/DDC/AUX pads, and global link/channel crossbar selection.
- `regDCIO_UNIPHY{1..4}_UNIPHY_MACRO_CNTL_RESERVED*`: large reserved register ranges for PHY macro control. The symbolic names preserve addressability but provide no semantic decoding in this file.
- `regPWRSEQ0_*`, `regPWRSEQ1_*`: panel power sequencing and backlight PWM control/state/delay registers.
- `regDSC_TOP*_*`, `regDSCCIF*_*`, `regDSCC*_*`, `regDC_PERFMON1{9,20}_*`: Display Stream Compression top/interface/core and related perfmon counters, including PPS config words, error metrics, rate-buffer fullness, and memory power.

Dependencies and integration role:
- This header depends on companion mask/shift/register-field headers elsewhere in the ASIC register tree; offsets alone are not enough to program bitfields safely.
- It is intended for low-level AMD display code that builds per-instance register maps and issues MMIO reads/writes through common register access macros.
- The repeated naming/offset structure suggests code generation from hardware IP descriptions; driver code can exploit that regularity when instantiating DP/DIG/AFMT/VPG/AUX blocks.

Risks:
- Instance confusion is easy: many blocks differ only by prefix (`DP2` vs `DP3`, `DIG3` vs `DIG4`) while register names are otherwise identical.
- `*_BASE_IDX` is uniformly `2` in this chunk; consumers must know what that index means externally, because this file does not explain it.
- Reserved `UNIPHY_MACRO_CNTL_RESERVED*` names expose addresses without semantics, so writes there are especially hazardous unless another source documents them.
- This is only a partial view; earlier/later chunks likely contain related instances (`DP0/1`, `DIG0/1`, more DSC blocks), so conclusions about full block coverage should be avoided.

Study notes:
- Naming pattern is consistent: `reg<INSTANCE>_<REGISTER>` plus `<REGISTER>_BASE_IDX`.
- AddressBlock comments are the best guide to hardware submodule boundaries.
- Cross-instance offsets are highly regular, which is useful when tracing how one logical encoder pipeline is replicated across multiple links.
- The DSC sections are the densest semantically: `DSC_TOP` is top-level control, `DSCCIF` is interface glue, and `DSCC` holds compression/PPS/error/rate-control state.
