## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

This chunk is a generated-style hardware register bitfield header for AMD DCN 3.5 display hardware. It defines `#define` constants for register field shifts and masks, mostly for OTG/OPTC display timing blocks, ODM memory power controls, DC perfmon, and DC I2C/DDC control/status registers. There is no executable logic here; its role is ABI-like source metadata for safe MMIO register packing/unpacking elsewhere in the AMDGPU display driver.

Important symbol patterns:

- `OTG1_*`, `OTG2_*`, `OTG3_*`: repeated output timing generator field definitions for multiple timing instances.
- `__SHIFT` macros give the bit offset of a field.
- `_MASK` macros give the corresponding bit mask, usually 32-bit values with `L` suffix.
- Timing fields include horizontal/vertical totals, blanking, sync positions, current counters, frame counters, interlace/stereo state, snapshot state, update locks, VUPDATE/VREADY/VSTARTUP controls, DRR controls, DSC start position, and CRC windows/data.
- Interrupt/status fields include vertical interrupt controls, global sync event bits, VSYNC nominal interrupts, trigger A/B controls, static-screen interrupts, and DRR timing interrupts.
- Shared/display infrastructure fields include `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL*`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER`.
- Perf counter fields are under `DC_PERFMON15_*`, covering counter selection, run/stop control, state, count values, interrupt status/ack, and read selectors.
- I2C/DDC fields are under `DC_I2C_*`, including software transaction setup, arbitration, interrupt control, DDC hardware status, EDID detect control, per-DDC speed/setup, transaction descriptors, and data indexing.

Dependencies are implicit preprocessor dependencies: C driver code can include this header and combine these masks/shifts with register read/write helpers. The chunk does not show include guards, includes, register address definitions, or helper macros, so the visible dependency surface is only macro names and numeric constants.

Integration role: this file likely pairs with address/register-name headers and AMD display code that programs DCN hardware. The naming convention lets shared register-access macros address fields by register and field name without hard-coded numeric literals in driver logic. Because these definitions represent hardware contracts, correctness matters for display timing, CRC validation, power gating, interrupts, EDID/DDC transactions, and dynamic refresh behavior.

Risks:

- A wrong mask/shift can silently program the wrong hardware bits, causing display timing failures, missed interrupts, bad DDC/EDID reads, CRC mismatch, or power-management bugs.
- The repeated OTG instance blocks are mechanically similar; copy-generation errors could affect only one pipe and be hard to diagnose.
- Some fields are status/ack/clear bits; using masks without respecting write-one-to-clear or read-only semantics in caller code can lose events.
- Several masks cover high bits such as `0x80000000L`; consumers should use unsigned-width-safe operations to avoid signed promotion surprises.
- This is a partial chunk; the file start/end, guards, generation provenance, and companion register-address macros are not visible.

Study notes: read this as a hardware schema, not as normal business logic. Group fields by hardware block first (`OTG`, `OPTC`, `ODM`, `DC_PERFMON`, `DC_I2C`), then by register name. For each field, `__SHIFT` plus `_MASK` is enough to extract or encode a value, but semantics such as valid enum values, clear behavior, and timing constraints must come from the hardware spec or caller code, not from this header alone.
