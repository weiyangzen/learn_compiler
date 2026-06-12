# Chunk Research: chunk_00690b7247de_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`  
Line range: 4823-7172

## Scope

This chunk is a generated-style AMD GPU register field mask header segment for GC 9.2.1. It contains only C preprocessor constants: no functions, structs, enums, inline helpers, or executable statements. Within the requested range there are 2,190 `#define` entries across 145 register-prefix groups. Each register group is expressed as paired `__SHIFT` and `_MASK` constants used by DRM/AMDGPU register programming code to pack, extract, or test bitfields in 32-bit MMIO register values.

The chunk begins at `GB_TILE_MODE11` and ends partway through `VM_CONTEXT13_CNTL`. It covers graphics buffer tiling/macrotile descriptors, color-buffer hardware control fields, graphics cache/eA controls, RMI controls/status, ATC L2 controls/status, VM L2 fault/status controls, and VM context control fields for contexts 0 through the first part of context 13.

## APIs And Exports

The exported API is the macro namespace consumed by other kernel C files and headers after including this generated register mask header. Macro names follow the pattern:

- `<REGISTER>__<FIELD>__SHIFT` for the bit offset.
- `<REGISTER>__<FIELD>_MASK` for the aligned bit mask.

Major register families visible in this chunk:

- `GB_TILE_MODE11` through `GB_TILE_MODE31`: tile mode fields for array mode, pipe config, tile split, micro-tile mode, and sample split.
- `GB_MACROTILE_MODE0` through `GB_MACROTILE_MODE15`: macrotiling bank/pipe/height/aspect fields.
- `CB_HW_CONTROL`, `CB_HW_CONTROL_1`, `CB_HW_CONTROL_2`, `CB_HW_CONTROL_3`, `CB_HW_MEM_ARBITER_RD`, `CB_HW_MEM_ARBITER_WR`, `CB_DCC_CONFIG`, `GC_USER_RB_REDUNDANCY`, and `GC_USER_RB_BACKEND_DISABLE`: color-buffer/backend control, arbitration, DCC, and render-backend redundancy/disable masks.
- `GCEA_*`: graphics cache/eA DSM, error injection, TCC crossbar credit/maxburst, probe, error status, DRAM bank arbitration, SDP backdoor credit, and SDP enable fields.
- `RMI_*`: RMI general control/status, subblock status, xbar config/arbitration, probe pop logic, UTC XNACK controls, demux, UTCL1 controls/status, TCIW formatter controls, scoreboard controls/status, clock control, and spare register fields.
- `ATC_L2_*`: ATC L2 control, cache data registers, status, clock-gating, memory light-sleep, and CGTT clock control fields.
- `VM_L2_*`, `VM_DUMMY_PAGE_FAULT_*`, and `VM_L2_PROTECTION_FAULT_*`: VM L2 cache control/status, invalidation controls, protection fault controls/status/address/default-address fields, identity aperture fields, MM group realtime class fields, reserved client ID bank select fields, parity control, and clock control.
- `VM_CONTEXT0_CNTL` through partial `VM_CONTEXT13_CNTL`: per-VM-context enable, page table depth/block size, retry policy, and protection fault interrupt/default fields.

These macros are intended to be combined with register address macros from companion headers, usually through AMDGPU helpers such as bitfield packing/extraction macros or direct mask/shift arithmetic in driver code.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is lexical organization:

1. Continuation of graphics buffer register field definitions from earlier tile-mode entries.
2. Color-buffer hardware control and render-backend control definitions.
3. Address block `gc_ea_gceadec2`, containing `GCEA_*` field definitions.
4. Address block `gc_rmi_rmidec`, containing `RMI_*` field definitions.
5. Address block `gc_utcl2_atcl2dec`, containing `ATC_L2_*` field definitions.
6. Address block `gc_utcl2_vml2pfdec`, containing VM L2, dummy page fault, and protection fault definitions.
7. Address block `gc_utcl2_vml2vcdec`, containing repeated VM context control definitions.

Consumers impose the actual control flow by reading or writing registers, waiting on status bits, clearing fault bits, programming context policy, or configuring arbitration/cache behavior.

## State Model

The chunk models hardware register state as named bitfields. Important state categories include:

- Tiling and macrotiling state: `GB_TILE_MODE*` and `GB_MACROTILE_MODE*` define how memory layout fields are encoded for graphics surfaces.
- Color-buffer/backend state: `CB_*` and `GC_USER_RB_*` fields describe hardware control toggles, memory arbitration limits, DCC settings, and RB redundancy/disable state.
- GCEA state: DSM single-write/error-injection controls, injection delay, probe routing, TCC/SDP credit counters, error-status clear/busy/FUE bits, and DRAM bank arbitration knobs.
- RMI state: xbar mux/harvest/loopback controls, error masks and combined status, per-subblock busy/error status, UTCL1 queue/credit/arb controls, XNACK handling, scoreboard behavior, and spare/debug fields.
- ATC L2 state: translation request counts, invalidate/cache update behavior, cache data register contents, busy/parity status, and clock/power gating timings.
- VM L2 and protection fault state: cache enable/invalidation modes, context-domain busy bits, page fault controls, recorded fault status/address, default physical page address, identity aperture bounds/offset, client-ID interrupt masks, retry fault controls, and parity controls.
- VM context state: per-context enablement, page table geometry, retry policy, and per-fault interrupt/default behavior for contexts 0-13, with context 13 incomplete in this chunk.

All values are compile-time constants. There is no storage allocated by this header.

## Dependencies

This chunk has no direct `#include` dependencies and defines no symbols requiring other local declarations. Its dependencies are semantic:

- It depends on AMD's GC 9.2.1 register specification being correct, because each mask must align with the corresponding shift and hardware bit layout.
- It depends on companion address/register headers that define register offsets for the same register names.
- It depends on conventional AMDGPU register helper usage, where masks and shifts are used consistently for 32-bit register read/modify/write operations.
- The trailing `L` suffix on masks makes these long integer constants; consumers should avoid assumptions that silently narrow or sign-extend when mixing with wider integer arithmetic.

## Risks

- Manual edits are high risk. A one-bit error in a `__SHIFT` or `_MASK` value can misprogram hardware registers, hide real errors, or corrupt fault reporting.
- Repeated register families are prone to copy/paste drift. `GB_TILE_MODE11-31`, `GB_MACROTILE_MODE0-15`, and `VM_CONTEXT*_CNTL` intentionally repeat layouts; a single inconsistent field may be difficult to spot in review.
- Some fields represent destructive or diagnostic behavior, including error injection, fault status clearing, crash-on-fault controls, dummy page fault controls, and cache invalidation. Incorrect use by consumers can change system behavior sharply.
- The chunk boundary splits a repeated register family: `VM_CONTEXT13_CNTL` masks continue after line 7172. Any per-register validation must include the next chunk before declaring context 13 complete.
- This file appears generated or specification-derived. Regenerating from a newer hardware database may overwrite local edits, so fixes should normally be made in the source specification or generator path rather than by hand.

## Unresolved Cross-Chunk References

- Earlier chunks define `GB_TILE_MODE0` through `GB_TILE_MODE10`; this chunk starts at `GB_TILE_MODE11`, so whole-family tile-mode analysis needs the previous chunk.
- Earlier chunks likely contain the file guard, license/header metadata, address macros in companion files, and definitions for preceding GC register blocks.
- The `VM_CONTEXT13_CNTL` group is incomplete at the end of this chunk. Lines after 7172 define the remaining `VALID`, `READ`, `WRITE`, and `EXECUTE` protection fault masks for context 13 and then continue into `VM_CONTEXT14_CNTL`.
- Consumer code that writes these registers is outside this chunk. This report cannot determine which fields are actively used, default-programmed, or hardware-workaround-specific without searching driver call sites.
