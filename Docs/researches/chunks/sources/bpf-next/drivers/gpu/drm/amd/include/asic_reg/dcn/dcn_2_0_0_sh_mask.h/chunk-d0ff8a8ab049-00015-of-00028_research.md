## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`

Partial header chunk for DCN 2.0 display hardware register bitfields. It is a data-only ABI/support header: nearly every symbol is a `#define` of `__SHIFT` and `__MASK` constants for memory-mapped register fields, organized by `// addressBlock:` comments. This chunk is not executable logic; its value is in giving driver code stable field encodings for register pack/unpack operations.

Important visible groups:
- `OTG5_*`: timing-generator/output-timing fields for one OPTC/OTG instance. Covers vertical/horizontal timing, DRR/vtotal control, triggers (`TRIGA/TRIGB`), stereo/interlace, CRC capture windows/data, snapshot/interrupt state, global sync/update-lock, GSL sync, DSC start position, and pipe update status.
- `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_*`: misc OPTC/ODM routing, synchronization, clock gating, and memory power control.
- `DC_PERFMON19_*` and later `DC_PERFMON20_*`: performance monitor counter selection, run/stop control, interrupt state, and 64-bit-ish value readout split across HI/LOW registers.
- `DC_I2C_*`: software/hardware DDC/I2C engine control, arbitration, per-DDC speed/setup, transactions/data FIFOs, EDID detect, and read-request interrupt reporting.
- `DIO_*`: DIO scratch registers, memory power/clock/reset management, HDMI RX status timer, PSP/generic interrupt mailboxes.
- `HPD0_*` through `HPD5_*`: per-hotplug pin interrupt state, debounce/toggle filtering, connection timing, and fast-train controls.
- `DP_AUX0_*`: start of DisplayPort AUX channel control/arbitration/interrupt/status definitions; the chunk ends mid-`DP_AUX0_AUX_SW_STATUS`.

Dependencies and integration role:
- Depends only on the C preprocessor; it exports constants for other AMD DRM/DC display code to use when reading/writing registers.
- The `addressBlock` comments are the main integration map: they separate IP blocks and channel instances so callers can choose the correct field constants for a given hardware engine.
- Companion code elsewhere must supply the actual register addresses and the read/modify/write helpers; this header only defines field positions and masks.

Risks and caveats:
- The chunk begins and ends mid-definition, so it is an incomplete view; do not assume adjacent macros or full block coverage.
- Similar blocks are repeated per instance (`OTG5`, `HPD0..5`, `DDC1..6`, `PERFMON19/20`), so using the wrong instance-specific macro is an easy integration bug.
- Some fields encode state/ACK/mask/type bits in the same register; callers must distinguish status polling from interrupt clearing carefully.
- These constants are effectively hardware ABI. Any mismatch between `SHIFT` and `MASK`, or any use against the wrong ASIC generation/block, would silently program the wrong bits.

Study notes:
- Read this header by block, not linearly. The `addressBlock` separators are the real structure.
- Most fields come in strict pairs: `FOO__BAR__SHIFT` and `FOO__BAR_MASK`.
- Naming is descriptive enough to recover intent: `*_INT_*`, `*_PWR_*`, `*_STATUS`, `*_CONTROL`, `*_WINDOW*`, `*_UPDATE_LOCK`, `*_CRC*`, `*_EDID_DETECT*`.
- For research, this chunk is best used as a register-field dictionary for OTG/OPTC, I2C/DDC, HPD, AUX, and perfmon-related code paths.
