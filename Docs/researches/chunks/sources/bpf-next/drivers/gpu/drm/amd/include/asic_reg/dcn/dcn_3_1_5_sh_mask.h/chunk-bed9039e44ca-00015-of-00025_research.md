## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.5 register shift/mask header. It defines bit positions (`__SHIFT`) and masks (`_MASK`) for display I/O register fields, mainly around HDMI/DIG blocks and DisplayPort encoder blocks. There is no executable logic here; its purpose is to let driver code safely compose, extract, and update memory-mapped hardware register fields.

Important visible register groups include:

- `DIG2_*` tail: HDMI generic packet line controls, HDMI double-buffer status/control, HDMI ACR CTS/N audio clock recovery fields, AFMT audio clock bits, DIG backend enable/mode/source/HPD selection, TMDS control/test pattern/DC balancer fields.
- `DP3_*`: DisplayPort link/video stream control, pixel format, MSA timing/colorimetry/VBID, DPHY training/scrambler/FEC/CRC/PRBS/fast-training controls, secondary-data packet controls, MST/MSE slot allocation, DSC fields, metadata transmission, ALPM, and GSP packet controls/status.
- `DIG3_*`: full DIG/HDMI/TMDS macro set for a third digital encoder instance, mirroring much of `DIG2_*` with instance-specific prefixes.
- `DP4_*`: beginning of a fourth DisplayPort block, mirroring `DP3_*`; the chunk ends mid-definition at `DP4_DP_ALPM_CNTL__DP_ML_PHY_SLEEP_SEND__SHIFT`.

Dependencies are implicit: C/C++ AMDGPU display driver code includes this header alongside register address headers and helper macros that apply these shift/mask constants to hardware register reads/writes. The `L` suffix marks mask constants as long integer literals, matching kernel register macro conventions.

Integration role: this file is ABI/binary-tooling relevant because these constants encode the hardware register layout for DCN 3.1.5. Any incorrect mask or shift can cause wrong MMIO programming for display link training, HDMI/DP packet scheduling, audio timing, DSC, MST, or double-buffer update sequencing.

Risks and study notes:

- The chunk starts and ends in the middle of the file, so nearby include guards, license text, register address definitions, and remaining `DP4` fields are not visible.
- Many blocks are replicated by display instance (`DIG2`, `DIG3`, `DP3`, `DP4`). Copy/paste or generation errors would be hard to spot manually; compare repeated instance blocks when auditing.
- Fields with `_PENDING`, `_TAKEN`, `_ACK`, `_CLR`, `_LOCK`, and `_DISABLE` names likely participate in hardware handshakes; using the wrong mask could hang updates or miss interrupts.
- Packed line-number fields commonly use low/high 16-bit halves, while packet enables/status bits occupy individual high bits. Callers must shift values before masking, not write raw line numbers into full registers.
- Several masks cover multi-bit control fields, not booleans, such as pixel encoding, component depth, DSC slice width, MSE rates, training timing, and GSP/MSO enables. These need validated enum/range values before register writes.
