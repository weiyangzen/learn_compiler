# Chunk Research: chunk_ae7a9b53e82b_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: `42420-44880`

## Scope

This chunk is a middle slice of the generated DCN 4.1.0 register shift/mask header. It contains only C preprocessor constants; there are no functions, structs, branches, loops, or direct MMIO accesses in the requested range.

The slice starts inside `DSCCIF0_DSCCIF_CONFIG0`, then covers DSC top/control definitions, full visible DSC compressor/controller blocks for instances 1 through 3, DCOH top and PHY mux blocks, DP AUX instances 0 through 3, HPD0, and the beginning of HPD1. It ends mid-register at `HPD1_DC_HPD_INT_CONTROL`, before that register's masks and the rest of HPD1.

## APIs And Data Defined

- Public API is macro based. Hardware fields are exposed as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,147 `#define` entries: 1,075 shift macros and 1,072 mask macros. The imbalance is caused by chunk boundaries: the first visible register is missing an earlier shift macro, and the last visible register contains only shifts.
- Register-comment grouping shows 25 address-block markers and 239 visible register comments.
- `DSCCIF0_DSCCIF_CONFIG0` tail: visible fields for DSC input pixel format, bits per component, and double-buffer update-pending state, but the `INPUT_PIXEL_FORMAT__SHIFT` is in the previous chunk.
- `DSC_TOP0` plus `DSC_TOP1` through `DSC_TOP3`: DSC clock enable/gating controls, debug enable/test clock selection, spare debug, and top test-debug index/data fields.
- `DSCC1`, `DSCC2`, and `DSCC3`: DSC compressor/controller fields for slice layout, rate-control buffer model size, output-buffer thresholds, double-buffer pending status, interrupt enables/status/clear bits, PPS configuration words 0 through 22, memory power controls, squared-error counters, max absolute error, output-buffer fullness, and rate-buffer model fullness.
- `DSCCIF1`, `DSCCIF2`, and `DSCCIF3`: input pixel format, bits per component, and update-pending fields for each DSC interface.
- `DCOH_TOP`: clock-control gates, clock enables, reference-clock selection, PHY wake gating, and spare register field.
- `PHY_MUX0` through `PHY_MUX3`: PHY mux enable, output selection, lane enable, PHY type, hotplug detect selection, AUX enable, and port type.
- `DP_AUX0` through `DP_AUX3`: AUX enable/reset/status, logical-service mode, HPD selection, arbitration, interrupt control, software and LS status/error flags, data/index windows, DPHY TX/RX timing controls, DPHY status, PHY wake control, and PHY wake status.
- `HPD0` and partial `HPD1`: hotplug detect status, sense bits, RX interrupt status, toggle filter timers, interrupt ACK/polarity/enable controls, HPD connection/RX timers, fast-train delay controls, and toggle filter delay controls. HPD1 is only visible through the shift macros for `HPD1_DC_HPD_INT_CONTROL`.

## Control Flow

There is no runtime control flow in this chunk. Runtime behavior is created by code that includes this header with the matching DCN 4.1.0 offset header and uses token-pasted register helper macros.

Typical downstream flow is:

1. A DCN401 source file includes `dcn_4_1_0_sh_mask.h` and the matching address/offset definitions.
2. Register-list macros such as `SR`, `SRI`, `SR_ARR_INIT`, `AUX_SF`, and `LE_SF` build tables of register addresses, shifts, and masks.
3. AMD Display Core helpers combine a register address with the generated shift/mask pair.
4. Runtime code performs read/modify/write, polling, status extraction, interrupt acknowledgement, or hardware initialization against MMIO registers.

Visible consumers in this tree include `dmub/src/dmub_dcn401.c`, `dc/resource/dcn401/dcn401_resource.c`, `dc/irq/dcn401/irq_service_dcn401.c`, `dc/gpio/dcn401/hw_translate_dcn401.c`, `dc/gpio/dcn401/hw_factory_dcn401.c`, `dc/clk_mgr/dcn401/dcn401_clk_mgr.c`, and `dc/dio/dcn401/dcn401_dio_link_encoder.h`.

## State And Data Effects

- The chunk itself has no mutable C state and allocates no storage.
- Its constants define bit positions in 32-bit hardware registers. Consumers use the masks and shifts to extract or update hardware state.
- DSC-related fields affect display stream compression programming, including slice geometry, PPS payload configuration, rate-control thresholds, compressor interrupts, memory power state, and diagnostic counters.
- DP AUX fields affect sideband communication used for DisplayPort DPCD/I2C-over-AUX operations, link service reads, HPD association, arbitration, reset sequencing, interrupt status, electrical timing, and PHY wake handshakes.
- HPD fields affect display hotplug detection, RX interrupt handling, connection/disconnection filtering, and fast-training timing.
- Status and clear/ACK fields are semantically stateful even though this header only defines constants. Examples include `*_UPDATE_PENDING`, AUX done/error/timeout flags, AUX/PHY wake ACK bits, DSCC overflow/underflow clear fields, and HPD interrupt ACK fields.

## Dependencies

- The matching DCN 4.1.0 offset/address header is required to map these field masks to MMIO offsets; this file only supplies field positions.
- Downstream code depends on AMD Display Core register helper macros and token-pasting conventions. The generated names must exactly match register-table fields used by DCN401 resource, IRQ, GPIO, AUX, link encoder, clock manager, and DMUB code.
- The DSCC/DSCCIF/DSC_TOP instance prefixes must align with matching DSC register addresses in adjacent generated headers.
- DP AUX and HPD fields are shared conceptually with common DCE/DCN helper headers such as `dce_aux.h` and DCN link-encoder register lists, but the included ASIC-specific mask header must match the active hardware generation.
- Hardware behavior, legal values, reset values, and write-one-to-clear semantics are not encoded here; they are defined by hardware documentation and by the downstream display driver code that programs these registers.

## Risks And Invariants

- The core invariant is that each complete field normally has a matching `__SHIFT` and `_MASK` macro. This chunk is not a standalone complete API because it starts and ends inside register definitions.
- `_MASK` constants are raw register bit masks, not unshifted logical field widths. Consumers must shift logical values by `__SHIFT` and merge using `_MASK`.
- Instance prefixes encode hardware block identity. Mixing `DSCC1` masks with `DSCC2` addresses, `DP_AUX0` masks with `DP_AUX3` addresses, or `HPD0` masks with `HPD1` addresses can compile while programming the wrong register instance.
- Interrupt/status/clear fields require careful write semantics. A generic read-modify-write through a clear or ACK bit can accidentally drop status, fail to clear an interrupt, or acknowledge an event at the wrong time.
- Generated repeated blocks are highly parallel across instances 1-3 and AUX 0-3. Copy/paste or generator drift between instances would be hard to detect through compilation because symbol names remain valid.
- Some fields are reserved/spare or debug-only. Treating these as normal functional controls can make behavior ASIC-revision dependent.
- DP AUX electrical timing fields are narrow bitfields. Incorrect masks or shifts can affect AUX transaction reliability rather than causing an obvious compile-time failure.

## Unresolved Cross-Chunk References

- The previous chunk contains the start of `DSCCIF0_DSCCIF_CONFIG0`, including at least `INPUT_PIXEL_FORMAT__SHIFT`, and likely the broader `DSCC0` block before it.
- The header guard, license, and earlier generated DCN 4.1.0 register families are outside this chunk.
- The following chunk completes `HPD1_DC_HPD_INT_CONTROL` masks and continues through the rest of HPD1 and later HPD instances.
- Companion offset definitions are outside this chunk and are required to verify that every visible register field has the intended `mm<REGISTER>` address and base index.
- Runtime semantics for DSC PPS fields, AUX transaction sequencing, HPD interrupt handling, and PHY wake handshakes are unresolved here; they require the downstream DCN401 driver paths and hardware specification.
