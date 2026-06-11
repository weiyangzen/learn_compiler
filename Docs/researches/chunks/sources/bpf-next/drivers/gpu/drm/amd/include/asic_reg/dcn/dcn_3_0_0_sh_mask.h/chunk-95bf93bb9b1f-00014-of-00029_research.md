## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`

This chunk is a generated register bitfield header for DCN 3.0 display output timing generator blocks, mostly `OTG3_`, `OTG4_`, and `OTG5_`, with the tail of `OTG2_`. It does not define behavior; it defines C preprocessor constants for register field `__SHIFT` and `__MASK` values that other AMD DRM display code can use to pack/unpack MMIO register values safely.

Important visible symbol families:
- Core timing/sync: `OTG*_OTG_H_TOTAL`, `H_BLANK_START_END`, `H_SYNC_A*`, `V_TOTAL*`, `V_BLANK_START_END`, `V_SYNC_A*`.
- Dynamic refresh and update timing: `V_TOTAL_CONTROL`, `V_TOTAL_INT_STATUS`, `VSTARTUP_PARAM`, `VUPDATE_PARAM`, `VREADY_PARAM`, `GLOBAL_SYNC_STATUS`, `DRR_*`, `DOUBLE_BUFFER_CONTROL`, `UPDATE_LOCK`, `MASTER_UPDATE_LOCK`, `VUPDATE_KEEPOUT`.
- Trigger/interrupt plumbing: `TRIGA_*`, `TRIGB_*`, `FORCE_COUNT_NOW_CNTL`, `VERTICAL_INTERRUPT{0,1,2}_*`, `INTERRUPT_CONTROL`, `SNAPSHOT_*`.
- Display mode/state: `CONTROL`, `INTERLACE_*`, `STEREO_*`, `3D_STRUCTURE_CONTROL`, `GSL_*`, `FLOW_CONTROL`, `CLOCK_CONTROL`.
- Diagnostics/readback: `STATUS*`, `PIXEL_DATA_READBACK*`, `CRC_CNTL*`, `CRC{0..3}_*`, `STATIC_SCREEN_CONTROL`, `PIPE_UPDATE_STATUS`.
- Compression/request-related: `DSC_START_POSITION`, `REQUEST_CONTROL`, `M_CONST_DTO{0,1}`.

Dependencies and integration role:
- These macros are consumed by lower-level display driver code that reads/writes ASIC registers for each OTG instance.
- The `addressBlock:` comments (`dce_dc_optc_otg3_dispdec`, etc.) show the hardware block partitioning the rest of the driver likely mirrors.
- The naming pattern is rigid: register name plus field name, each exposing separate shift/mask constants. That strongly suggests code-generation from an ASIC register database rather than handwritten maintenance.

Risks visible in this chunk:
- Extremely high duplication across `OTG3`, `OTG4`, and `OTG5`; any consumer using the wrong instance prefix can silently program the wrong hardware block.
- No type safety or helper abstractions here; misuse of mask/shift pairs is easy in call sites.
- This chunk is partial at both ends, so it omits surrounding register definitions and any companion address-offset header needed to actually locate these registers.
- `L`-suffixed masks assume conventional C integer semantics; consumers must still avoid width/sign mistakes when combining fields.
- Some fields are clearly stateful or edge-triggered (`*_CLEAR`, `*_OCCURRED`, `*_PENDING`), so incorrect write ordering in consumers would be a behavioral risk, though not resolvable from this header alone.

Study notes:
- Read these macros by register family, not linearly: timing, interrupts, CRC/debug, DRR, stereo/3D, global update lock.
- The repeated shape across OTG instances means understanding one block largely transfers to the others; only the instance prefix changes.
- `__SHIFT` gives bit position; `__MASK` gives the field bitmask already placed in-register.
- This file alone is best treated as ABI metadata for the MMIO layout, not business logic.
