# Chunk Research: chunk_c5a90a308429_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h`  
Line range: 1-4039

## Scope And Role

This chunk is the beginning of the generated AMD DCE 11.2 register bitfield header. It contains the license, the `DCE_11_2_SH_MASK_H` include guard, and 4014 `#define` constants that describe register field masks and shifts. There are no functions, types, storage definitions, or executable statements in this range.

The visible macro contract follows the generated naming pattern:

- `<REGISTER>__<FIELD>_MASK` gives the unshifted 32-bit register bit mask for a field.
- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for the same field.

These macros are intended to be paired with register-address macros from `dce_11_2_d.h` and with AMD display helper macros such as `get_reg_field_value` and `set_reg_field_value`, which use the register and field names to select the matching mask and shift definitions.

## APIs And Visible Entry Points

The only public interface in this chunk is the preprocessor namespace exported by the header:

- Include guard: `DCE_11_2_SH_MASK_H`.
- Power-gating fields for display pipes `PIPE0_PG_*` through `PIPE5_PG_*`, including force-on, power-gate enable, PGFSM read data, debug power status, desired/requested power state, and PGFSM power status.
- `DCPG_*` interrupt, request, PGFSM, status, and test-debug fields for display core power-gating control.
- Backlight/PWM and ABM fields under `BL1_PWM_*`, `DC_ABM1_*`, and `ABM_TEST_DEBUG_*`, covering ambient/user/target/current duty values, ABM enable/update controls, double-buffer locks, ACE slope/threshold tables, histogram/light-sensor readback, sample rates, result bins, and ABM debug status.
- CRTC timing and control fields under `CRTC_*`, covering horizontal/vertical totals and blanking, sync A/B, vertical-total controls, trigger controls, stereo/3D state, CRTC enable/blanking, interlace, status counters, snapshots, interrupts, test patterns, master update locks, colors, CRC windows/data, external timing sync, static-screen detection, global-swap-lock controls, and debug selectors.
- Analog DAC fields under `DAC_*`, covering enable/source selection, CRC, sync tristate, autodetect, force output, powerdown, control, comparator, power control, FIFO status, and DAC debug.
- Performance monitor/counter fields under `PERFCOUNTER_*` and `PERFMON_*`, including counter selection, state, interrupt/ack status, read values, and debug access.
- Clock-generation and synchronization fields under `REFCLK_*`, `DCCG_*`, `DPREFCLK_*`, `DCE_VERSION`, `AVSYNC_*`, `DMCU_SMU_*`, `SMU_*`, `DAC_CLK_ENABLE`, `DVO_CLK_ENABLE`, `DISPCLK_*`, `SCLK_*`, `PIXCLK*`, `PHYPLL*`, `MICROSECOND_TIME_BASE_DIV`, `MILLISECOND_TIME_BASE_DIV`, and per-CRTC pixel-rate/DTO controls.
- Memory/interface fields under `DMIF_*`, `PIPE*_ARBITRATION_CONTROL3`, `PIPE*_MAX_REQUESTS`, `DVMM_*`, `MCIF_*`, `RBBMIF_*`, `DCI_*`, and per-pipe DMIF buffer controls.
- DCIO/physical-output fields under `DC_GENERIC*`, `DC_PAD_EXTERN_SIG`, `DC_REF_CLK_CNTL`, `DC_GPIO_DEBUG`, `UNIPHY*`, impedance calibration registers, pin straps, DVO/LVTMA/backlight controls, GSL pads, GPU timer controls, DCIO clock/debug/soft-reset/DPCS interrupt/semaphore/test-debug fields, generic GPIO fields, and the start of DDC GPIO fields.

The line range ends inside `DC_GPIO_DDC2_MASK`; only the first two DDC2 clock fields are visible in this chunk.

## Control Flow

There is no runtime control flow. The compiler/preprocessor only evaluates the include guard and expands constants where downstream C code includes this header.

The effective usage flow is external:

1. A DCE 11.2 implementation file includes `dce/dce_11_2_d.h` for `mm...` register addresses.
2. It includes this header for matching `..._MASK` and `...__SHIFT` field constants.
3. Driver helpers read or write a 32-bit register value and combine the mask/shift pair to extract or update the requested field.

The macro order mirrors the register-documentation order and mostly matches the address order in `dce_11_2_d.h`. Some register groups are repeated per pipe, CRTC, PHY, DTO, or generic GPIO lane with identical field layouts and different macro prefixes.

## State And Data

This chunk defines hardware-layout data only. It has no mutable C state, but the constants describe hardware state surfaces that driver code can observe or mutate:

- Power state: pipe power-gating force/enable/status bits, DCPG interrupts, PGFSM request/status bits, and clock-gate disable/turn-on/turn-off delay controls.
- Display timing state: CRTC totals, blanking, sync windows, vertical total min/max, current counters, frame counters, snapshots, trigger events, stereo/3D flags, CRC capture windows, and external timing sync state.
- Backlight and adaptive backlight state: PWM levels, ABM enable paths, histogram/light-sensor data, sample-rate counters, lock/update-pending bits, and debug/interrupt clear bits.
- Memory/interface state: DMIF arbitration/status, DVMM PTE/fault controls, MCIF write-combine/VMID controls, RBBMIF timeout/status bits, DCI memory power and reset controls.
- Output/PHY/GPIO state: DAC control, DVO/LVTMA power sequencing, UNIPHY link/channel/impedance controls, DCIO DPCS interrupt status, semaphores, generic GPIO output/enable/readback fields, and the beginning of DDC GPIO fields.

All values are integer constants, generally fitting in 32 bits. Full-register fields use `0xffffffff`; single-bit fields use powers of two; multi-bit fields use contiguous masks with the matching shift.

## Dependencies

This header has no `#include` directives in the visible range. Its practical dependencies are naming and generation contracts with other AMD display register headers and helper code:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_d.h` provides the corresponding `mm<REGISTER>` address macros. For example, this chunk's early `PIPE*_PG_*`, `DCPG_*`, `BL1_PWM_*`, `DC_ABM1_*`, and `CRTC_*` field names align with register addresses visible at the top of `dce_11_2_d.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_enum.h` is the sibling generated enum header for this ASIC generation, though this chunk itself does not reference enum names.
- Include sites visible in this repository include DCE 11.2 display/power-management code such as `display/dc/hwss/dce112/dce112_hwseq.c`, `display/dc/dce112/dce112_compressor.c`, `display/dc/clk_mgr/dce112/dce112_clk_mgr.c`, `display/dc/resource/dce112/dce112_resource.c`, and `pm/powerplay/smumgr/vegam_smumgr.c`.
- Downstream code depends on helper macros/functions outside this file, such as `set_reg_field_value`, `get_reg_field_value`, `dm_read_reg`, and `dm_write_reg`, to apply these constants correctly.

## Risks And Edge Cases

- This is generated hardware documentation. Manual edits risk drifting from AMD's register database and from the sibling address/enum headers.
- The chunk's macros live in the global preprocessor namespace. Collisions are avoided by verbose register/field prefixes, but there is no C namespacing.
- Correctness depends on exact spelling alignment among register-address macros, mask/shift macros, and helper macro token-pasting. A renamed field or register prefix breaks compile-time expansion rather than failing at runtime.
- Some fields are write-one-to-clear, status, lock, update-pending, power-gate, or reset controls. The mask header does not encode access semantics; callers must know from surrounding driver logic or hardware documentation whether a field is read-only, self-clearing, destructive on write, or requires polling.
- Several groups expose duplicated layouts for pipes, CRTCs, PHYs, DTOs, and GPIO lanes. Copy/paste mistakes in users of these macros can compile cleanly while targeting the wrong instance.
- Full-width masks such as `0xffffffff` are plain integer constants. In unusual arithmetic contexts they can be treated as unsigned or signed depending on the compiler rules and surrounding expression; normal kernel register-helper usage should keep them in `uint32_t`-style paths.
- The requested range stops mid-register group at `DC_GPIO_DDC2_MASK`. Any analysis of the complete DDC2 layout and subsequent DDC/AUX/HPD GPIO groups requires later chunks.

## Unresolved Cross-Chunk References

- The closing `#endif /* DCE_11_2_SH_MASK_H */` is outside this chunk at the end of the full file.
- The rest of `DC_GPIO_DDC2_MASK` continues after line 4039, followed by the remaining DCE 11.2 GPIO/DDC/AUX/HPD and later register field definitions.
- Higher-level behavior for these fields is implemented in DCE 11.2 driver source files outside this header. This chunk only provides bit positions, not sequencing rules for power gating, timing updates, ABM programming, memory-interface setup, PHY programming, or interrupt handling.
- Full per-file analysis must correlate this chunk with later chunks of `dce_11_2_sh_mask.h`, the sibling `dce_11_2_d.h` address definitions, and actual include-site usage to distinguish actively used fields from generated-but-unused register documentation.
