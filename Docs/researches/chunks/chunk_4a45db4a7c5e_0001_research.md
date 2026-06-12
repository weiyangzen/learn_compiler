# Chunk Research: chunk_4a45db4a7c5e_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_enum.h`
Line range: 1-4833

## Scope and Role

This chunk begins the generated-style AMD DCE 11.2 register enumeration header. It includes the AMD/MIT license block, the `DCE_11_2_ENUM_H` include guard, and 931 visible `typedef enum` declarations that assign symbolic names to hardware register field values.

The file is not executable driver logic. Its public surface is a large set of C enum typedefs used by AMD display code and generated register programming helpers to make bitfield values readable when programming DCE 11.2 display hardware. The visible chunk covers display controller timing, clock, GPIO, graphics plane, HDMI/TMDS/DIG/DP/AUX, formatter, line buffer, scaler, color management, underlay, watermark, and Azalia audio enum families.

The requested range ends exactly at line 4833 on the opening line of `AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES_PROCESSING_WIDGET`. That enum's body and closing typedef name are outside this chunk, as are the rest of the header and final `#endif`.

## Visible APIs

- The include guard API starts with `#ifndef DCE_11_2_ENUM_H` and `#define DCE_11_2_ENUM_H`, making this header idempotent for C consumers.
- The main API is a set of enum typedef names. Each enum name generally follows `<register>_<field>` naming, and each enumerator generally follows `<register>_<field>_<semantic_value>` or a shorter block-specific semantic prefix.
- CRTC/timing APIs include control, blanking, interlace, sync polarity, trigger A/B source and polarity, force-count, flow control, update locking, vertical interrupts, CRC selection, external timing sync, static-screen override, 3D structure, and horizontal repetition enums.
- Performance and clocking APIs include `PERFCOUNTER_*`, `PERFMON_*`, generic `ENABLE`/`ENABLE_CLOCK`, `DCCG_*`, reference-clock source selections, pixel-rate PLL source selections, DVO clock skew controls, audio DTO source selections, debug clock/output selectors, ramp/fifo/error-detect controls, clock branch resets, and soft-reset selectors.
- DCIO/DCIOCHIP APIs include generic signal mux selections, UNIPHY clock and channel selections, external pad signal selections, GPIO debug controls, HPD mask modes, LVTMA power sequencing, backlight PWM controls, GSL/swaplock/genlock selectors, GPU timer selectors, lane and interrupt selectors, impedance calibration timing, AUX pad/electrical controls, mask/enable field widths, and reference-source selectors.
- DCP graphics plane APIs include graphics enable, depth/format, tiling geometry, array/microtile mode, endian swap, RGBA crossbar routing, update locks, surface update status, DFQ controls, page-flip interrupt controls, prescale/CSC/denorm/rounding/keyer modes, degamma/gamut/regamma/dither controls, cursor and cursor2 modes, LUT programming formats, CRC controls, GSL/flip/stereosync settings, rotation, XDMA underflow, and surface counter controls.
- HDMI/TMDS/DIG/AFMT APIs include HDMI keepout, clock channel rate, null/audio/ACR/infoframe/generic packet send/continuous controls, audio delays, deep color depth, TMDS pixel/color format and control channel test selectors, DIG front-end source/stereosync selections, FIFO/debug/CRC/test-pattern controls, AFMT audio packet/source/CRC controls, and DIG back-end mode/HPD selection.
- DisplayPort APIs include link-training completion, embedded panel mode, pixel encoding, dynamic/YCbCr range, component depth, MSA override controls, lane count, stream-disable deferral/status/masks, video timing and M/N generation, enhanced frame mode, DPHY lane/test/training/CRC/PRBS controls, secondary packet/audio/timestamp controls, MST stream allocation controls, HBR2 pattern mode, fast training controls, AUX arbitration/SW/interrupt/reference/timing/window/threshold/error/reset controls, and AUX GTC sync controls.
- Formatter, line-buffer, scaler, and color-management APIs include FBC idle mask bits, FMT pixel/subsampling/bit-depth/dither/clamp/CRC/debug controls, LB data format, vline/vblank interrupt and sync reset controls, MVP flip/swap-lock controls, LBV pixel/memory/sync controls, SCL coefficient RAM and scaling mode/tap/replication/update/sharpness controls, SCLV interlace/update controls, and `COL_MAN_*` CSC/gamma/prescale/denorm/global-passthrough settings.
- Underlay and watermark APIs include `UNP_*` graphics, tiling, format, color expansion, video format, crossbar, lock/update, stereo/stack interlace, CRC, rotation, pixel drop, buffer mode, plus `WATERMARK_MASK_CONTROL`.
- Azalia audio APIs visible at the end include codec reset, audio port connectivity, controller enable/status, global capabilities/control/status, stream synchronization for streams 0-15, CORB/RIRB sizing and pointer reset, immediate command status, DMA position buffer enable, output stream descriptor status/control/format fields, F2 converter and pin-control fields, latency counter control, and F0 converter/pin/input-converter/input-pin widget capability enums through the beginning of one incomplete input-pin processing-widget enum.

## Control Flow

There is no runtime control flow in this chunk. It contains declarations only: enum constants are consumed by other compilation units when they build register values, compare decoded register fields, or document expected bitfield values.

The only preprocessor flow visible is the header guard. Because the closing `#endif` is after line 4833, this chunk is an opening fragment of a larger guarded header. A consumer cannot compile only this line range as a standalone header because line 4833 starts an enum definition that is completed later.

The implicit flow encoded by the declarations is hardware state-machine selection rather than C execution. Examples include CRTC trigger source selection, interrupt clear/mask/type values, DCCG clock source and reset selectors, DP link-training and AUX transaction controls, HDMI packet send/continuous controls, scaler update locks, and Azalia stream reset/run/status fields. Those enums must be interpreted by code that knows the target register and field layout.

## State and Data Model

- The chunk defines symbolic integer states for DCE 11.2 register fields. Values are explicit hexadecimal constants, so the ABI is the numeric hardware encoding rather than the compiler-assigned enum order.
- Most enums are binary `FALSE/TRUE`, `DISABLE/ENABLE`, `NOOP/FORCE`, masked/unmasked, asserted/deasserted, active/idle, or not-set/set state wrappers.
- Multi-value enums represent mux selections, lane/channel selections, component depth, pixel formats, tiling geometry, PLL/reference sources, timing modes, sample rates, channel counts, FIFO/CRC/debug selectors, scaler tap counts, and packet/audio formatting choices.
- Many fields include reserved or undefined encodings. The header preserves these encodings as named enum constants rather than hiding them, which lets low-level register code express exact hardware values and avoid accidental renumbering.
- Some enum families repeat the same semantic pattern for several hardware instances: `STREAM_0_SYNCHRONIZATION` through `STREAM_15_SYNCHRONIZATION`, GSL0/GSL1/GSL2 selectors, CRTC vertical interrupt 0/1/2 controls, cursor/cursor2 controls, TMDS CTL0-CTL3 controls, DPHY lane 0-3 selections, and RGB component LUT/prescale formats.
- The enum type names do not create storage. The actual mutable state is in hardware registers and in driver code that writes bitfields using these constants.

## Dependencies

- This header depends only on the C preprocessor and C enum syntax in the visible range; there are no `#include` directives or local type dependencies before line 4833.
- Practical consumers depend on companion AMD register headers in the same generated register family, such as address and shift/mask headers, to know which numeric enum value belongs in which register bitfield.
- The semantic dependency is DCE 11.2 hardware documentation. The enum values are register encodings; changing a value changes hardware programming behavior.
- Driver code using these enums is likely under AMDGPU display paths that program CRTC, DCCG, DCIO, DCP, DIG, DP AUX, FMT, LB, SCL, color-management, underlay, watermark, and Azalia audio blocks.
- The chunk relies on the rest of this same header for syntactic completion, because the last visible enum starts at line 4833 and its enumerators are outside the requested range.

## Risks and Invariants

- Numeric values are hardware ABI. Reordering, renaming with value changes, or replacing explicit constants with implicit enum numbering would be unsafe.
- Several enum values are sparse or non-monotonic. Examples visible in this chunk include trigger source selectors, DP/HBR2 patterns, DCP array modes, DCP CRC source selection, SCL horizontal tap counts, and many reserved encodings. Consumers must not assume contiguous values from 0 to the last listed entry.
- The names contain generated spelling and consistency issues such as `OCCURED`, `PROGRASSIVE`, `PAHSE`, `RESETET`, `ATTAMPS`, `STEAM`, `CAPABLILITY`, and `PROCESING`. These are part of the exposed token API in this header; correcting spelling can break users even if numeric values stay unchanged.
- Some enum names are generic enough to collide if used carelessly outside guarded include scopes, notably `ENABLE`, `ENABLE_CLOCK`, `SurfaceEndian`-style families later in the file, and short enumerator names in some block-specific enums. This chunk itself defines globally visible C enum tags, typedefs, and enumerators.
- Many enum typedefs have identical two-value layouts but distinct type names. Collapsing them to a shared enum would reduce duplication but would lose register-field context and can obscure code review of hardware programming.
- The chunk ends mid-declaration. Any automated chunk parser must treat `AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES_PROCESSING_WIDGET` as unresolved until the next chunk supplies its enumerators and closing typedef.
- Because the header is generated-style documentation, manual edits risk drifting from ASIC register specs and from matching generated address/mask headers.

## Unresolved Cross-Chunk References

- The body and closing typedef for `AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES_PROCESSING_WIDGET` continue after line 4833.
- The rest of `dce_11_2_enum.h` after this chunk contains additional enum families not covered here and the closing `#endif /* DCE_11_2_ENUM_H */`.
- Actual register address definitions, bit shifts, and masks are not in this chunk. Cross-reference companion `dce_11_2_*` headers to map these values to concrete registers and fields.
- This chunk does not show any driver call sites. Consumers that write CRTC, DCP, DCCG, DCIO, DIG/DP/HDMI/FMT/LB/SCL/UNP/Azalia registers are needed to determine which enum constants are actively used and which are documentation-only.
- Runtime behavior for interrupt ack/mask fields, clock/reset sequencing, link training, AUX transactions, scaler updates, and audio stream control is implemented outside this header in AMDGPU display driver code.
