## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

Partial view of an AMD GPU register shift/mask header for GC 11.0.3. The chunk contains preprocessor `#define`s only: each register field is represented by a `__SHIFT` constant and a corresponding `_MASK` constant for packing/unpacking 32-bit MMIO register values.

Purpose: provide bitfield metadata for low-level AMD DRM code that programs or reads GPU blocks. No functions, types, includes, or executable logic are visible.

Important visible register groups:
- `DB_*`: depth buffer/debug and fine-grain clock-gating controls, FIFO depths, backend disable/redundancy, address/backend layout.
- `CB_*`: color buffer hardware controls, DCC configuration, cache eviction, memory arbitration, FGCG override.
- `GCEA_*`: large set of graphics client/SDP arbitration, DRAM/IO client-to-group maps, priority coefficients, virtual channel credits/reserves, MAM controls, EDC/DSM error counters and injection controls, probe/error status.
- `SPI_*`: queue/event and export throttle controls.
- `RMI_*`: RMI general control/status, subblock status, crossbar config, UTCL1 controls, formatter controls.

Dependencies and integration role:
- This file is a C preprocessor ABI surface for hardware register access. Call sites can combine masks and shifts with register read/write helpers.
- Address-block comments such as `gc_gceadec`, `gc_gceadec2`, `gc_gceadec3`, `gc_spipdec2`, and `gc_rmi_rmidec` divide the visible constants by hardware block.
- The constants encode hardware layout, not policy. Any driver behavior using them depends on separate source files not included in this chunk.

Risks:
- Bit definitions are highly sensitive: a wrong mask or shift can silently program unrelated hardware fields.
- Many masks cover high bits, e.g. `0x80000000L` and `0xC0000000L`; users should keep operations unsigned-width-safe.
- Repeated patterned fields, especially `CID0`-`CID31`, virtual-channel reserves, and read/write twins, are easy to mechanically mistype.
- Several fields are named `RESERVED`, `SPARE`, or error-injection related; writing them without documented hardware guidance is risky.
- This chunk begins and ends mid-file, so the first and last register definitions are incomplete in this view.

Study notes:
- Read macros as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`.
- For field extraction, the intended pattern is `(value & MASK) >> SHIFT`.
- For field construction, use `(field << SHIFT) & MASK`.
- The visible file is best treated as generated or vendor-derived register metadata; edits should be mechanical and verified against the authoritative register spec.
