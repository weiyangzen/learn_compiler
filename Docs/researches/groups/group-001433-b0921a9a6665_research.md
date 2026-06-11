## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn20/irq_service_dcn20.c`
- Purpose: DCN2.0 IRQ backend that maps hardware interrupt `src_id`/`ext_id` pairs into `enum dc_irq_source` values and supplies a per-source register programming table.
- Important symbols: `to_dal_irq_source_dcn20`, `irq_source_info_dcn20`, `IRQ_REG_ENTRY`, `hpd_int_entry`, `vblank_int_entry`, `dal_irq_service_dcn20_create`.
- Dependencies: generic service code from `irq_service.c`, legacy helpers from `dce110/irq_service_dce110.h` (`hpd0_ack`, dummy handlers), and register offset/mask headers for DCN 2.0 plus `irqsrcs_dcn_1_0.h`.
- Integration role: instantiated by higher-level display init, then used by generic `dal_irq_service_set/ack/to_irq_source`; the static table defines enable/ack/status registers for HPD, HPD RX, page-flip, VUPDATE, VBLANK, and VLINE0.
- Risks/study notes: many entries intentionally use dummy handlers, so enabling unsupported sources will warn/assert in generic code; HPD uses `ext_id` fan-out because one `src_id` covers both plug and RX interrupts; macro-heavy register construction means enum ordering in `irq_types.h` must stay aligned with the designated initializers.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn20/irq_service_dcn20.h`
- Purpose: minimal constructor declaration for the DCN2.0 IRQ service.
- Important symbols: `dal_irq_service_dcn20_create`.
- Dependencies: includes shared `../irq_service.h` for `struct irq_service` and init types.
- Integration role: public per-IP entry point consumed by display resource creation code.
- Risks/study notes: no version-specific data here; all behavior lives in the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn201/irq_service_dcn201.c`
- Purpose: DCN2.0.1/Cyan Skillfish IRQ service with a reduced source map compared with full DCN2.0.
- Important symbols: `to_dal_irq_source_dcn201`, `irq_source_info_dcn201`, `vupdate_no_lock_int_entry`, `dal_irq_service_dcn201_create`.
- Dependencies: same generic IRQ layer and DCE110 HPD helpers, but register headers come from `dcn_2_0_1_*` and `cyan_skillfish_ip_offset.h`; source IDs remain from `irqsrcs_dcn_1_0.h`.
- Integration role: defines only the active subset for this ASIC variant: 2 HPDs, 2 HPD RX, 2 VBLANK/VUPDATE/VLINE0, 4 PFLIPs, and extensive dummy padding to preserve global enum index positions.
- Risks/study notes: `vupdate_int_entry` exists but is unused, suggesting older/non-no-lock handling was left in place; there are two `#define BASE(seg)` definitions back-to-back, functionally equivalent but a maintenance smell.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn201/irq_service_dcn201.h`
- Purpose: constructor declaration for DCN2.0.1 IRQ service.
- Important symbols: `dal_irq_service_dcn201_create`.
- Dependencies: shared `../irq_service.h`.
- Integration role: exposes the ASIC-specific factory.
- Risks/study notes: header is intentionally thin; version selection happens elsewhere.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn21/irq_service_dcn21.c`
- Purpose: DCN2.1/Renoir IRQ service, extending prior mappings with DMUB outbox support.
- Important symbols: `to_dal_irq_source_dcn21`, `dmub_outbox_int_entry`, `IRQ_REG_ENTRY_DMUB`, `irq_source_info_dcn21`.
- Dependencies: generic IRQ layer, DCE110 HPD ACK helper, DCN 2.1 register headers, Renoir IP offsets, DCN 1.0 source IDs.
- Integration role: provides the normal per-source register table plus a DMUB-specific entry using `SRI_DMUB` and `DMCUB_INTERRUPT_*` registers; generic service logic then handles set/ack.
- Risks/study notes: `DC_IRQ_SOURCE_DMCUB_OUTBOX` is handled here but not in older variants, so any common caller must gate by service table support; HPD entries only cover five ports in the static table even though the decode switch handles six.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn21/irq_service_dcn21.h`
- Purpose: constructor declaration for DCN2.1 IRQ service.
- Important symbols: `dal_irq_service_dcn21_create`.
- Dependencies: shared IRQ service types.
- Integration role: factory interface only.
- Risks/study notes: none beyond standard include contract.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn30/irq_service_dcn30.c`
- Purpose: DCN3.0 IRQ service for Sienna Cichlid-class hardware, including high-priority DMUB outbox 0 signaling.
- Important symbols: `to_dal_irq_source_dcn30`, `dmub_trace_int_entry`, `irq_source_info_dcn30`, `IRQ_REG_ENTRY_DMUB`.
- Dependencies: generic IRQ code, DCE110 helper layer, DCN 3.0 / DPCS / MMHUB / NBIO offset+mask headers, though the actual table primarily uses DCN and DMUB macros.
- Integration role: binds GPU interrupt source IDs to DAL sources and precomputes the MMIO programming data for set/ack operations.
- Risks/study notes: several included offset headers are not visibly used in this file, so they may be historical carry-over; DMUB source maps to `DC_IRQ_SOURCE_DMCUB_OUTBOX0` rather than `...OUTBOX`, which matters when comparing later generations.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn30/irq_service_dcn30.h`
- Purpose: factory declaration for DCN3.0 IRQ service.
- Important symbols: `dal_irq_service_dcn30_create`.
- Dependencies: `../irq_service.h`.
- Integration role: public constructor symbol.
- Risks/study notes: standard pattern header.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn302/irq_service_dcn302.c`
- Purpose: DCN3.0.2/Dimgrey Cavefish IRQ service with a narrower active hardware set than full DCN3.0.
- Important symbols: `to_dal_irq_source_dcn302`, `irq_source_info_dcn302`, `dmub_trace_int_entry`, table macros for HPD/PFLIP/VBLANK/VUPDATE/VLINE0.
- Dependencies: generic IRQ code, DCE110 helper layer, `dcn_3_0_0_*` headers, `dimgrey_cavefish_ip_offset.h`, DCN source IDs.
- Integration role: same service contract as other generations but with only five HPDs/PFLIPs/VBLANKs/etc. populated and the rest omitted or dummy-filled.
- Risks/study notes: formatting is inconsistent, but the bigger functional point is that the static designated initializer shape differs from nearby files, so cross-port diffing requires care; DMUB macro is defined after first use site in source order but still valid because macro expansion occurs later in preprocessing.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn302/irq_service_dcn302.h`
- Purpose: constructor declaration for DCN3.0.2 IRQ service.
- Important symbols: `dal_irq_service_dcn302_create`.
- Dependencies: shared IRQ service types.
- Integration role: per-ASIC factory exposure.
- Risks/study notes: none.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn303/irq_service_dcn303.c`
- Purpose: compact DCN3.0.3 IRQ service for a 2-pipe/2-HPD configuration.
- Important symbols: `to_dal_irq_source_dcn303`, `irq_source_info_dcn303`, HPD/PFLIP/VUPDATE/VBLANK/VLINE0 entry macros.
- Dependencies: generic IRQ layer, DCE110 helper layer, `dcn_3_0_3_*` register metadata, `sienna_cichlid_ip_offset.h`, DCN source ID definitions.
- Integration role: supports a much smaller table footprint while preserving DAL source numbering through explicit dummy entries.
- Risks/study notes: only two HPDs, two flips, and two timing generators are wired; callers that assume six display pipes must rely on enum/table entries, not decode-switch size alone.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn303/irq_service_dcn303.h`
- Purpose: constructor declaration for DCN3.0.3 IRQ service.
- Important symbols: `dal_irq_service_dcn303_create`.
- Dependencies: `../irq_service.h`.
- Integration role: simple factory header.
- Risks/study notes: none.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c`
- Purpose: DCN3.1.2/Yellow Carp IRQ service, similar to DCN2.1 but with 4-display timing coverage and DMUB outbox.
- Important symbols: `to_dal_irq_source_dcn31`, `dmub_outbox_int_entry`, `irq_source_info_dcn31`, `SRI` using `reg`-prefixed symbols instead of `mm`.
- Dependencies: generic IRQ code, DCE110 helpers, `yellow_carp_offset.h`, `dcn_3_1_2_*`, source ID header.
- Integration role: provides the register map for the display interrupt service used by generic enable/ack logic.
- Risks/study notes: only four VBLANK/VUPDATE/VLINE0 entries are backed by hardware despite the decode switch mapping six logical instances; the `SRI` macro switched naming convention (`reg...`) compared with older `mm...` generations, so register headers must match precisely.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.h`
- Purpose: constructor declaration for DCN3.1 IRQ service.
- Important symbols: `dal_irq_service_dcn31_create`.
- Dependencies: shared IRQ service API.
- Integration role: ASIC-specific factory export.
- Risks/study notes: none.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.c`
- Purpose: DCN3.1.4 IRQ service, structurally very close to DCN3.1 with explicit local base-segment constant definition.
- Important symbols: `DCN_BASE__INST0_SEG2`, `to_dal_irq_source_dcn314`, `irq_source_info_dcn314`, `dmub_outbox_int_entry`.
- Dependencies: generic IRQ service, DCE110 helpers, `dcn_3_1_4_*` headers, DCN source ID definitions.
- Integration role: same factory/table pattern as other ASICs; `irq_service->info` points at the static table after generic construction.
- Risks/study notes: file hardcodes `DCN_BASE__INST0_SEG2` locally instead of taking it from an offset header, so future register layout changes would require manual sync.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.h`
- Purpose: declaration of the DCN3.1.4 constructor.
- Important symbols: `dal_irq_service_dcn314_create`.
- Dependencies: shared IRQ service types.
- Integration role: header-level factory exposure.
- Risks/study notes: none.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn315/irq_service_dcn315.c`
- Purpose: DCN3.1.5 IRQ service with more locally defined base segments than earlier 3.1 variants.
- Important symbols: local `DCN_BASE__INST0_SEG[0-5]`, `to_dal_irq_source_dcn315`, `irq_source_info_dcn315`, DMUB/HPD/VBLANK/VUPDATE/VLINE0 macros.
- Dependencies: generic IRQ layer, DCE110 helper layer, `dcn_3_1_5_*` headers, DCN source ID header.
- Integration role: static table-backed interrupt service for a 4-display active configuration plus DMUB outbox.
- Risks/study notes: hardcoded segment constants are a portability hazard; despite decode support for six VBLANK/VUPDATE/VLINE0 instances, only four are present in the table.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn315/irq_service_dcn315.h`
- Purpose: constructor declaration for DCN3.1.5 IRQ service.
- Important symbols: `dal_irq_service_dcn315_create`.
- Dependencies: `../irq_service.h`.
- Integration role: factory entry point.
- Risks/study notes: none.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`
- Purpose: DCN3.2 IRQ service, notable for exposing VLINE1 and VLINE2 interrupt registers in addition to VLINE0.
- Important symbols: `vline1_int_entry`, `vline2_int_entry`, `irq_source_info_dcn32`, `to_dal_irq_source_dcn32`.
- Dependencies: generic IRQ layer, DCE110 helper layer, `dcn_3_2_0_*` headers, source IDs.
- Integration role: extends the standard per-source table so higher layers can use multiple programmable line interrupts per timing generator where present.
- Risks/study notes: decode switch only maps VLINE0 sources; VLINE1/VLINE2 exist only as programmable table entries, not as decoded hardware interrupt IDs here. Table ordering near DMUB/VUPDATE/VLINE blocks differs from earlier generations but still relies on exact enum positions.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.h`
- Purpose: declaration of DCN3.2 IRQ service factory.
- Important symbols: `dal_irq_service_dcn32_create`.
- Dependencies: shared service header.
- Integration role: public constructor only.
- Risks/study notes: none.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn35/irq_service_dcn35.c`
- Purpose: DCN3.5 IRQ service that moves from a fully static designated initializer to runtime table population using `ctx->dcn_reg_offsets`.
- Important symbols: `BASE_INNER(seg) ctx->dcn_reg_offsets[seg]`, mutable `irq_source_info_dcn35`, `dcn35_irq_init_part_1/2`, `REG_STRUCT`.
- Dependencies: generic IRQ code, DCE110 helpers, `dcn_3_5_0_*` headers, `struct dc_context` from init data.
- Integration role: during `dcn35_irq_construct`, macros fill the global table with computed register addresses before wiring it into `irq_service`.
- Risks/study notes: runtime initialization makes the table context-sensitive and mutable; because `irq_source_info_dcn35` is file-static shared storage, concurrent construction for different contexts would overwrite entries. This is a key behavioral difference from earlier `const` tables.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn35/irq_service_dcn35.h`
- Purpose: constructor declaration for DCN3.5 IRQ service.
- Important symbols: `dal_irq_service_dcn35_create`.
- Dependencies: shared IRQ service header.
- Integration role: exported factory.
- Risks/study notes: none.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c`
- Purpose: DCN3.5.1 IRQ service; same runtime-initialized pattern as DCN3.5, with split init macros wrapped in braces.
- Important symbols: `irq_source_info_dcn351`, `dcn351_irq_init_part_1/2`, `to_dal_irq_source_dcn351`, `BASE_INNER(seg) ctx->dcn_reg_offsets[seg]`.
- Dependencies: generic IRQ service, DCE110 helpers, `dcn_3_5_1_*` headers, DCN source IDs.
- Integration role: fills a mutable IRQ table at construct time, then attaches it to the generic service.
- Risks/study notes: shares the same global mutable-table risk as DCN3.5; the init macros include many dummy placements to preserve enum alignment and should be audited carefully if `irq_types.h` changes.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.h`
- Purpose: declaration of DCN3.5.1 factory.
- Important symbols: `dal_irq_service_dcn351_create`.
- Dependencies: shared IRQ service API.
- Integration role: simple constructor export.
- Risks/study notes: none.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c`
- Purpose: DCN3.6 IRQ service; structurally another runtime-built table variant for four active display pipes plus DMUB outbox.
- Important symbols: `irq_source_info_dcn36`, `dcn36_irq_init_part_1/2`, `to_dal_irq_source_dcn36`, mutable `irq_service_funcs_dcn36`.
- Dependencies: generic IRQ code, DCE110 helpers, `dcn_3_6_0_*` headers, context-derived register base offsets.
- Integration role: constructor computes the per-source table using `ctx->dcn_reg_offsets`, then generic service methods consume it.
- Risks/study notes: same shared mutable-table concern as DCN3.5/3.5.1; copyright and SPDX indicate this is the newest visible generation, so it is a useful reference for current table shape.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.h`
- Purpose: declaration of the DCN3.6 IRQ service constructor.
- Important symbols: `dal_irq_service_dcn36_create`.
- Dependencies: shared IRQ service header.
- Integration role: factory declaration only.
- Risks/study notes: none.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`
- Purpose: DCN4.1 IRQ service with static `const` table again and support for VLINE0/1/2 plus DMUB outbox.
- Important symbols: `to_dal_irq_source_dcn401`, `irq_source_info_dcn401`, `vline1_int_entry`, `vline2_int_entry`.
- Dependencies: generic IRQ layer, DCE110 helpers, `dcn_4_1_0_*` headers, local `DCN_BASE__INST0_SEG2`.
- Integration role: supplies compile-time register metadata and source decoding for the DCN4.1 generation.
- Risks/study notes: table only backs four HPD and four PFLIP instances despite decoder cases for six; unlike 3.5+ runtime variants, this returns to immutable static table construction.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.h`
- Purpose: declaration of DCN4.1 IRQ service factory.
- Important symbols: `dal_irq_service_dcn401_create`.
- Dependencies: shared IRQ service types.
- Integration role: constructor export.
- Risks/study notes: none.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
- Purpose: DCN4.2 IRQ service, very similar to DCN4.1 but with clearer table comments and a different allocator call.
- Important symbols: `to_dal_irq_source_dcn42`, `irq_source_info_dcn42`, `dmub_outbox_int_entry`, `dal_irq_service_dcn42_create`.
- Dependencies: generic IRQ code, DCE110 HPD helpers, `dcn_4_2_0_*` register headers, DCN source IDs.
- Integration role: static table-backed service for four HPD/RX/PFLIP pipelines and VBLANK/VUPDATE/VLINE0/1/2 support.
- Risks/study notes: constructor uses `kzalloc(sizeof(*irq_service), GFP_KERNEL)` instead of the `kzalloc_obj(*irq_service)` macro used elsewhere; header includes DCE110 service header instead of `../irq_service.h`, so its public dependency surface is broader.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.h`
- Purpose: declaration of the DCN4.2 factory.
- Important symbols: `dal_irq_service_dcn42_create`.
- Dependencies: includes `../dce110/irq_service_dce110.h` rather than the local base header.
- Integration role: exposes the constructor for higher-level ASIC selection code.
- Risks/study notes: unusual include choice may leak more definitions than necessary and diverges from the pattern used by most sibling headers.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/irq_service.c`
- Purpose: generic IRQ service implementation shared by all generation-specific backends.
- Important symbols: `dal_irq_service_construct/destroy/set/ack/to_irq_source`, `dal_irq_service_set_generic`, `dal_irq_service_ack_generic`, `hpd0_ack`, `hpd1_ack`, `find_irq_source_info`.
- Dependencies: `dm_read_reg/dm_write_reg`, logging macros, `reg_helper.h` field helpers, `irq_service_interface.h`, and generation-specific headers included for build composition.
- Integration role: all per-generation services only supply `irq_service->info` and `irq_service->funcs`; this file performs actual enable/ack MMIO writes and special HPD polarity toggling based on sensed pin state.
- Risks/study notes: dummy handlers intentionally warn and assert when used; `find_irq_source_info` trusts table shape and enum alignment; HPD ACK behavior is stateful because it flips interrupt polarity after each acknowledge.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/irq_service.h`
- Purpose: internal IRQ service data model and helper prototypes.
- Important symbols: `struct irq_source_info_funcs`, `struct irq_source_info`, `struct irq_service_funcs`, `struct irq_service`, plus prototypes for generic set/ack and HPD helpers.
- Dependencies: public interface header and `irq_types.h`.
- Integration role: the contract between generic code and generation-specific table builders; every backend fills `irq_source_info` records matching this layout.
- Risks/study notes: `src_id`/`ext_id` fields exist in `struct irq_source_info` but are unused in the visible generation tables, so current lookup is enum-indexed, not source-id-driven.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq_types.h`
- Purpose: central ABI-like enum definitions for all display IRQ sources and related interrupt parameter types.
- Important symbols: `enum dc_irq_source`, `DAL_IRQ_SOURCES_NUMBER`, `enum irq_type`, `struct dc_interrupt_params`, `DAL_VALID_IRQ_SRC_NUM`.
- Dependencies: `os_types.h`; forward declares `struct dc_context`.
- Integration role: all IRQ tables rely on exact enum ordering, and comments explicitly state that order must match the base driver; later source tables use these enum values as direct array indices.
- Risks/study notes: this is the most coupling-sensitive file in the subset. Adding/reordering entries without updating every generation table and any base-driver expectations would silently corrupt interrupt mapping.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/Makefile`
- Purpose: build manifest for the DAL link subcomponent.
- Important symbols/configuration: `LINK`, `LINK_ACCESSORIES`, `LINK_HWSS`, `LINK_PROTOCOLS`, and the `AMD_DISPLAY_FILES += ...` aggregations.
- Dependencies: relies on `AMDDALPATH` and `AMD_DISPLAY_FILES` being defined by higher-level makefiles.
- Integration role: explicitly includes `link/accessories/link_dp_trace.o` and `link/accessories/link_dp_cts.o`, so the CTS/trace code in this work item is part of the built display stack.
- Risks/study notes: object lists are hand-maintained; omissions here would silently exclude source files from the driver even if code compiles standalone.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/accessories/link_dp_cts.c`
- Purpose: DisplayPort compliance-test and automated-test support, covering DPCD-driven link retraining, PHY/audio/video test pattern handling, and preferred link/training overrides.
- Important symbols: `dp_handle_automated_test`, `dp_set_test_pattern`, `dp_retrain_link_dp_test`, `dp_test_send_phy_test_pattern`, `dp_set_preferred_link_settings`, `dp_set_preferred_training_settings`.
- Dependencies: broad linkage into link services, DPCD IO, DP training/PHY/capability helpers, DC core state/pipe objects, DMUB hardware lock manager, audio/clock programming paths, and helper callbacks in `dc->hwss` / `link_hwss`.
- Integration role: reacts to sink-issued DP test requests via DPCD registers, mutates link state, programs hardware test patterns, optionally retrains links, and updates stream attributes/infoframes for video compliance patterns.
- Risks/study notes: this file is highly stateful and touches live pipes, DPMS, clocks, DMUB locks, and DPCD side effects; it assumes a valid active `pipe_ctx` for the link; many branches distinguish 8b/10b vs 128b/132b encoding; comments call out known instability for CP2520/HBR2 eye patterns and skip-video-pattern logic is currently ignored in `dp_retrain_link_dp_test`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/accessories/link_dp_cts.h`
- Purpose: public prototypes for DP CTS/test-pattern helpers.
- Important symbols: `dp_handle_automated_test`, `dp_set_test_pattern`, `dp_set_preferred_link_settings`, `dp_set_preferred_training_settings`.
- Dependencies: `link_service.h` for core link and training types.
- Integration role: interface consumed by other link-management code when handling compliance events or debug overrides.
- Risks/study notes: header exposes operational entry points but no state model; behavior depends heavily on mutable `struct dc_link`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/accessories/link_dp_trace.c`
- Purpose: lightweight bookkeeping for DP link-training and eDP power timing traces stored inside `struct dc_link`.
- Important symbols: `dp_trace_init/reset`, `dp_trace_detect_lt_init`, `dp_trace_commit_lt_init`, `dp_trace_lt_*`, `dp_trace_source_sequence`.
- Dependencies: `link_dp_trace.h`, `link_dpcd.h`, and `dm_get_timestamp`; writes `DP_SOURCE_SEQUENCE` only when `enable_driver_sequence_debug` is enabled.
- Integration role: gives the rest of the link stack cheap counters/timestamps for training failures, totals, link loss, and panel power sequencing without external storage.
- Risks/study notes: no locking is visible; all state lives in `link->dp_trace`, so concurrent updates would rely on higher-level serialization. `dp_trace_reset` clears the initialization flag too because it zeroes the whole struct.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/accessories/link_dp_trace.h`
- Purpose: declarations for the DP trace utility API.
- Important symbols: all `dp_trace_*` prototypes plus `dp_trace_source_sequence`.
- Dependencies: `link_service.h`.
- Integration role: accessor/mutator surface for any code that wants to record or query DP trace state on a link.
- Risks/study notes: interface is intentionally granular; there is no bulk snapshot API in the visible subset.
