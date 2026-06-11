## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 9.0 hardware. It contains only C preprocessor constants: each register field gets a `__SHIFT` and `__MASK` macro used by driver code to pack, unpack, test, and update 32-bit MMIO register values.

Important visible register groups include:

- `GDS_*`: GDS EDC/error injection and diagnostic controls, including single/double error counts, DSM irritator data selection, error injection delay, and watchdog counter fields.
- `DB_*`: depth buffer/debug controls, watermarks, FIFO depths, cache policies, DFSM controls, exception controls, subtile/MSAA layout, and depth/stencil compression/debug override bits.
- `CC_RB_*`, `GC_USER_RB_*`, `GB_*`, `CB_*`: render backend redundancy/disable controls, graphics backend address configuration, tile/macro-tile mode layouts, color buffer hardware controls, cache/tag/FIFO sizing, DCC config, memory arbitration weights, and workaround/debug disable bits.
- `RMI_*`: render memory interface controls/status, xbar arbitration, UTCL1 controls, formatter controls, scoreboard/flush status, clock control, spare bits, and XNACK/fault-related controls.
- `ATC_L2_*`: address translation cache L2 control/status, cache data fields, invalidation behavior, parity status, and clock/power gating controls.
- `VM_L2_*` and `VM_CONTEXT*_CNTL`: virtual memory L2 cache controls, invalidation, protection fault controls/status/address registers, dummy page fault registers, context identity aperture registers, parity/ECC counters, and VM context permission/fault policy fields.

Dependencies are implicit rather than expressed: users of this header must combine these masks with register addresses from sibling AMD ASIC register headers and helper macros/functions elsewhere in the DRM AMDGPU stack. The naming convention encodes `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; the macros are plain integer constants with `L` suffix and no type safety.

Integration role: this file is ABI-adjacent hardware-description source. It lets C driver code manipulate GC 9.0 MMIO registers without hard-coded bit positions. The visible fields affect GPU memory translation, page fault reporting, render backend topology, color/depth buffer behavior, cache policy, arbitration, clock gating, ECC/parity reporting, and diagnostic/error-injection paths.

Risks and sharp edges:

- Bitfield mistakes are hardware-critical: wrong masks/shifts can silently program unrelated fields in MMIO registers.
- Several fields are debug, workaround, fault, parity, ECC, or error-injection controls; accidental use can degrade stability or mask real hardware faults.
- Repeated patterned blocks such as `GB_TILE_MODE0` through `GB_TILE_MODE31`, `GB_MACROTILE_MODE0` through `15`, and `VM_CONTEXT0_CNTL` through `4` invite copy/paste assumptions; verify each field width and mask before generalizing.
- Some names contain “UNUSED”, “RESERVED”, “SPARE”, or workaround-style labels. Driver code should avoid assigning meaning beyond the documented mask unless paired with known hardware guidance.
- Full-register masks like `0xFFFFFFFFL` appear for address/data fields; callers must still respect address width and register pairing, especially `LO32`/`HI32` fault and aperture registers.

Study notes: read this as a hardware schema, not executable logic. The most useful way to navigate it is by address block comments: `gc_rbdec` for render/color/depth backend behavior, `gc_rmi_rmidec` for memory interface and xbar/scoreboard state, `gc_utcl2_atcl2dec` for ATC L2 translation cache, and `gc_utcl2_vml2*` for VM L2 and context controls. For code review, check whether call sites use masks with matching register families and whether values are shifted before masking consistently.
