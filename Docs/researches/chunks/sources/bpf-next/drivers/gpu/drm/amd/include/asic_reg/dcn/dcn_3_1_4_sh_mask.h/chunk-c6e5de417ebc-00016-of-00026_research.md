## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`

**Purpose:** Partial generated AMD DCN 3.1.4 register field header. This chunk defines `#define` constants for bit shifts and masks used to pack, unpack, and test display hardware register fields. It contains no executable logic, types, or inline helpers.

**Visible register blocks and symbols:**
- `DP_AUX3_*` tail and `DP_AUX4_*`: DisplayPort AUX channel control/status fields for AUX enable/reset, software AUX transactions, link-service status, AUX arbitration, interrupts, DPHY TX/RX timing, GTC sync, and PHY wake handshakes.
- `VPG0_*` and start of `VPG1_*`: VPG generic packet access/data registers, generic packet frame/immediate update bits, status, memory power, ISRC/MPEG infoframe data.
- `AFMT0_*`: audio formatter fields for HDMI/DP audio packet control, IEC 60958 channel status, audio infoframe data, CRC, ramp/test controls, FIFO/status acknowledgements, source selection, and memory power.
- `DME0_*`: metadata engine enable, stream type, double-buffer pending/taken state, missed transmission flags, and memory power state.
- `DIG0_*`: digital encoder frontend/backend, FIFO, HDMI packet generation, ACR values, generic packet controls, TMDS control/test patterns, double-buffer state, and forced disable.
- `DP0_*`: DisplayPort link/video/secondary-data/FEC/MST/MSO/ALPM controls, MSA timing parameters, DPHY training/scrambler/CRC/PRBS fields, GSP secondary packet controls, and AUX-less ALPM state.

**Important conventions:**
- Every field generally has paired macros:
  - `REGISTER__FIELD__SHIFT`
  - `REGISTER__FIELD_MASK`
- Masks are 32-bit hexadecimal constants with `L` suffix, e.g. `0x00000001L`, `0xFFFF0000L`.
- Multi-instance hardware blocks are encoded in macro prefixes, e.g. `DP_AUX4_`, `VPG0_`, `DIG0_`, `DP0_`.
- Some fields intentionally alias the same bit, such as `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ` both at shift `0x10` with mask `0x00010000L`.

**Dependencies and integration role:** This header is meant to be consumed by AMD DRM/DC display code that already knows register addresses and uses these shift/mask constants for MMIO field programming. The visible chunk does not include address definitions, accessors, include guards, or helper macros, so its direct role is bitfield metadata rather than register I/O.

**Risks:**
- Manual edits are high risk because the file is repetitive and likely generated from hardware register specs.
- Incorrect shift/mask pairs can silently program the wrong hardware bits.
- Fields named like `*_MASK_MASK` are legitimate generated names for mask-control fields, but easy to misread.
- The chunk starts and ends mid-file, so include guards, generation comments, and surrounding register blocks are not visible.

**Study notes:** Read macro names as `block_instance_register__field`. For a register write, callers likely clear `FIELD_MASK`, shift a value by `FIELD__SHIFT`, then OR it into the register value. The visible blocks map major display-output responsibilities: AUX communication, packet/infoframe generation, audio formatting, HDMI/TMDS output, DisplayPort main-link training, secondary data packets, MST/MSO allocation, and ALPM power behavior.
