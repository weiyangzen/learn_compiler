# Chunk Research: chunk_3e513afbd5a7_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/soc21_enum.h`
Line range: 1-8612

## Scope

This chunk is the opening slice of the generated AMD SoC21 enum header. It contains the AMD MIT-style license, opens the `_soc21_ENUM_HEADER` include guard, defines non-driver-build `GL__*` compatibility aliases for blend constants, and then declares hardware enum values from the top-level `Chip Enums` section through `HPO_TOP_TEST_CLK_SEL`.

The range is data-only C header content. It contains no functions, structs, inline helpers, executable statements, or register accesses. The visible API is a large collection of `typedef enum ... { ... } NAME;` declarations whose enumerators encode hardware register-field values for GFX/cache/perf, SDMA, display pipe, hub, color, timing, audio, link, AUX, I2C, DIO, DME, VPG, AFMT, and HPO_TOP blocks.

The chunk contains 789 complete `typedef enum` declarations. It ends after the complete `HPO_TOP_TEST_CLK_SEL` enum and immediately before the body of the next `DP_STREAM_MAPPER_DP_STREAM_LINK_TARGET` enum, so it is not a complete standalone header slice.

## APIs And Data Defined

- Include guard API: `_soc21_ENUM_HEADER` is opened here and closed much later in the file.
- Conditional compatibility aliases: when `_DRIVER_BUILD` and `GL_ZERO` are not defined, `GL__ZERO`, `GL__ONE`, `GL__SRC_COLOR`, and related `GL__*` names alias blend enum values such as `BLEND_ZERO` and `BLEND_ONE`. The target `BLEND_*` enum values are outside this chunk.
- Public enum typedefs: every visible enum is exported as both an enum tag and typedef name, for example `DSM_DATA_SEL`, `SDMA_PERF_SEL`, `SURFACE_PIXEL_FORMAT`, `CURSOR_MODE`, `DP_PIXEL_ENCODING`, `TMDS_COLOR_FORMAT`, `DIO_DBG_BLOCK_SEL`, and `HPO_TOP_TEST_CLK_SEL`.
- GFX/cache/perf/VM-related values appear first: DSM error injection controls, SIMD count, GATCL/UTCL request and fault types, GL0/GL1/GL2/TCC cache policies, `MTYPE`, `TCC_MTYPE`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `RMI_CID`, read/write policies, and SDMA performance selector enums.
- Display color and scaler values include CNVC, DSCL, CM, MPCC OGAM/MCM, DPG, FMT, OPP, and color-space/gamma/LUT controls. `SURFACE_PIXEL_FORMAT` is the largest early display data enum, mapping hardware numeric values to ARGB/RGBA/YUV planar, packed, float, mono, and fixed formats.
- HUBP/HUBPREQ/HUBPRET/CURSOR values define surface layout, PTE/meta chunk sizing, DCC flags, MALL use, virtual memory page/group sizing, flip behavior, request FIFO sizing, crossbar routing, memory power controls, cursor mode/pitch/request/stereo/system/TMZ controls, and metadata update states.
- Timing and composition values include MPC configuration, MPCC blending/stereo/overlap controls, OPP pipe CRC/test/debug controls, DSCRM enablement, and a large OTG group covering master update locks, stereo, trigger sources, CRC, vertical interrupts, dynamic refresh, sync polarity, vtotal control, and update locks.
- Firmware/control and clocking values include DMCUB timer/window/access enums, RBBMIF invalid register access type, IHC interrupt destination/status enums, DMU/SMU interrupt and clock-on controls, and DCCG DTO/clock/reset/test-clock/source-selection enums.
- Link/output values include HPD interrupt controls, DP DPHY/test/link-training/FEC/DSC/secondary packet/pixel encoding enums, DIG/HDMI/TMDS packet and encoding controls, DP AUX arbitration/PHY/error/reset/timing enums, DOUT I2C arbitration/control/DDC/transaction enums, DIO miscellaneous debug/power/reset/protection controls, DME/VPG memory power controls, AFMT audio packet/CRC/source/infoframe controls, and HPO_TOP clock gating/test-clock controls.

## Control Flow

There is no runtime control flow in this chunk. The enums are compile-time symbolic constants that are later consumed by register programming, table construction, and bitfield update code.

The typical consuming flow is:

1. A SoC21/GFX11/DCN source file includes `soc21_enum.h` directly or indirectly alongside generated offset and shift/mask headers.
2. Code uses enum constants as numeric register-field payloads or as symbolic names in generated field tables.
3. Register helpers such as `REG_SET_FIELD`, `REG_UPDATE`, `HUBP_SF`, `SE_SF`, `TF_SF`, and related token-pasting macros combine field names with matching `*_SHIFT`/`*_MASK` definitions from other headers.
4. The resulting values are written to hardware registers by the relevant display, graphics, KFD, or firmware-control code.

Visible direct inclusion in this repository is `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v11.c`, which includes `soc21_enum.h` for GFX11 queue manager setup. That file uses `SH_MEM_ALIGNMENT_MODE_UNALIGNED`, but that specific enum is outside this line range, so this chunk is only the first part of the include's needed API.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers treat the enumerator values as hardware ABI constants. Changing a value changes the bit pattern programmed into a register field.
- Display state affected by downstream consumers includes surface format selection, cursor setup, scaler mode, color conversion, LUT selection, gamma/remap behavior, DCC and surface flip behavior, OTG timing/trigger/CRC/interrupt state, DP/HDMI/TMDS stream encoding, AUX transactions, I2C/DDC transactions, AFMT audio packets, and memory power states.
- GFX/KFD/perf state affected by downstream consumers includes cache policy, memory type, UTCL/GATCL request behavior, SDMA performance event selection, and hardware performance-monitor modes.
- Many enums encode enable/disable or status polarity where `0` is not always "disabled" semantically. Examples include some reset, ready, mask, and request-state enums. Callers must use the named constant or a checked hardware table rather than assuming boolean polarity.
- Several enums intentionally have sparse values or reserved holes, including SDMA performance selectors, DIO debug block selection, DP pattern controls, and surface pixel formats. Dense-range iteration over these enum domains would be unsafe unless it explicitly accounts for reserved encodings.

## Dependencies

- Matching register field widths, masks, and shifts live in generated `*_sh_mask.h` headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/`, especially GC/GFX and DCN SoC21-era headers. This chunk provides field values, not field positions.
- Register offsets live in generated `*_offset.h` headers under the same `asic_reg` tree. Enum constants here are meaningful only when paired with the correct register and field definitions.
- Direct user visible in this checkout: `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v11.c` includes this header with `gc/gc_11_0_0_offset.h` and `gc/gc_11_0_0_sh_mask.h`.
- Display code uses matching field names heavily even when this exact header is not directly included in a source file. Examples include `SURFACE_PIXEL_FORMAT` in HUBP programming, `CURSOR_MODE` in HUBP/DPP cursor setup, and `DP_PIXEL_ENCODING`/`TMDS_COLOR_FORMAT` in stream encoder programming.
- Neighbor enum headers such as `navi10_enum.h`, `vega10_enum.h`, and `soc24_enum.h` define related ASIC-generation contracts. Some names and values match across generations, but this file is SoC21-specific and should not be generalized without comparing generated sources.
- The conditional `GL__*` aliases depend on `BLEND_*` enumerators that are later in `soc21_enum.h`, outside this chunk.

## Risks And Invariants

- Numeric fidelity is the primary invariant. These values are hardware contracts; changing a single literal can compile cleanly while programming the wrong register field value.
- Typedef and enumerator names are API surface. Token-pasting register helpers, generated field tables, and C code rely on exact spelling such as `SURFACE_PIXEL_FORMAT`, `DP_PIXEL_ENCODING`, `TMDS_COLOR_FORMAT`, and `CACHE_POLICY`-style field names.
- The header is generated-style and global. Many enumerator names are short or generic, such as `ENABLE`, `SOFT_RESET`, `INT_MASK`, `NOT_SENT`, and `FORCE_SENT`; adding unrelated enums or including conflicting headers can create namespace collisions.
- Several enums use shared or generic enumerator names across hardware concepts. Consumers should avoid assuming a value's meaning from the numeric literal alone; the same literal can represent different hardware semantics in different fields.
- Reserved entries and gaps must be preserved. They often document invalid hardware encodings and keep later values aligned with the register spec.
- Boolean-looking enums are not uniformly active-high or active-low. For example some fields name `*_MASKED` at `0` and `*_UNMASK` at `1`, while others encode enable/disable or reset state differently.
- The chunk starts the include guard but does not close it. Parsing only this line range as a standalone C header will fail unless the parser tolerates incomplete preprocessing structure.
- The `GL__*` aliases refer forward to blend constants not visible in this chunk. A local-only symbol resolver will incorrectly mark them unresolved unless it merges later chunks.
- The line range ends on a section boundary but before the next enum definition. A chunk-local enum counter sees only complete declarations through `HPO_TOP_TEST_CLK_SEL`.

## Unresolved Cross-Chunk References

- Lines after 8612 contain the `DP_STREAM_MAPPER` enum body begun by the comment at the end of this chunk, additional display and graphics enum groups, the `BLEND_*` constants referenced by the early `GL__*` aliases, `SH_MEM_ALIGNMENT_MODE` used by the direct KFD include consumer, and the final `#endif`.
- The exact register fields associated with these enum values require matching `soc21`/`gc_11_0_0`/DCN shift-mask headers outside this chunk.
- The runtime paths that decide which values to program are outside this file, primarily in KFD queue manager code, amdgpu GFX/GMC interrupt and memory setup, and AMD display HUBP/DPP/DIO/OTG/DCCG/DMUB resource and hardware-sequencer code.
- The generator or hardware database that produced `soc21_enum.h` is not present in this chunk, so reserved holes, spelling anomalies, and ASIC-generation deltas cannot be independently verified here.
- Other chunks of the same file are needed to determine whether every conditional alias, generic field name, and later SoC21 enum remains namespace-compatible with this opening slice.
