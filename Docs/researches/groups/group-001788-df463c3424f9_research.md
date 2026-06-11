## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_combios.c`
Purpose: legacy Radeon COMBIOS parser and executor. It reads BIOS tables, derives display/I2C/clock/power metadata, builds legacy connector topology, runs ASIC init scripts, and updates BIOS scratch registers used for firmware-driver coordination.

Important symbols/configuration:
- `enum radeon_combios_table_offset`, `enum radeon_combios_ddc`, `enum radeon_combios_connector`: table IDs and legacy connector/DDC encodings.
- `combios_get_table_offset()`: core table resolver; mixes absolute header offsets with relative offsets chained through other tables.
- Hardcoded EDID path: `radeon_combios_check_hardcoded_edid()`, `radeon_bios_get_hardcoded_edid()`.
- I2C setup: `combios_setup_i2c_bus()`, `radeon_combios_get_i2c_info_from_table()`, `radeon_combios_i2c_init()`.
- Display metadata extraction: `radeon_combios_get_clock_info()`, `radeon_combios_get_tv_info()`, `radeon_combios_get_lvds_info()`, TMDS helpers, DAC helpers.
- Connector construction: `radeon_get_legacy_connector_info_from_table()`, `radeon_get_legacy_connector_info_from_bios()`, plus many board-specific quirks.
- Power/thermal path: `radeon_combios_get_power_modes()` parses overdrive/powerplay tables and may instantiate I2C thermal devices.
- BIOS script execution: `combios_parse_mmio_table()`, `combios_parse_pll_table()`, `combios_parse_ram_reset_table()`, `radeon_combios_asic_init()`.

Dependencies:
- Heavy reliance on Radeon BIOS/register macros: `RBIOS*`, `RREG*`, `WREG*`, PLL/MMIO register definitions, `CHIP_*` family checks.
- DRM EDID helpers, DRM mode helpers, Radeon I2C/encoder/connector helpers, Linux I2C client creation.
- Optional PPC platform probing under `CONFIG_PPC_PMAC` / `CONFIG_PPC64`.

Integration role:
- Supplies the non-ATOM display path with connector inventory, panel timings, TMDS/LVDS/DAC tuning, and BIOS-owned scratch state.
- Also programs early hardware state from BIOS command tables before normal KMS operation.

Risks:
- BIOS table parsing is pointer/offset heavy and mostly trust-based; malformed VBIOS data can misroute execution.
- Family-specific DDC remapping and board-ID quirks are fragile and hard to audit.
- ASIC init interprets BIOS opcodes into direct MMIO/PLL writes, so bad offsets or wrong family assumptions are high impact.
- Power-state allocation has partial failure paths and only very limited power-state coverage.

Study notes:
- Read this as three layers: table lookup, data extraction, then side effects.
- The biggest integration seams are `radeon_add_legacy_connector()`, `radeon_add_legacy_encoder()`, `radeon_i2c_create()/lookup()`, and scratch-register writers.
- The connector-table fallback logic matters: explicit BIOS connector info, then DFP/CRT heuristics, then platform tables.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_connectors.c`
Purpose: DRM connector implementation for Radeon. It owns detection, EDID retrieval, mode enumeration/validation, connector properties, hotplug handling, and creation of both ATOM and legacy connector objects.

Important symbols/configuration:
- Hotplug and retrain path: `radeon_connector_hotplug()`.
- Color depth policy: `radeon_get_monitor_bpc()` clamps HDMI deep color by ASIC generation, module params, and EDID TMDS limits.
- EDID path: `radeon_connector_get_edid()`, `radeon_connector_free_edid()`, `radeon_ddc_get_modes()`.
- Native panel mode helpers: `radeon_get_native_mode()`, `radeon_fp_native_mode()`, `radeon_fixup_lvds_native_mode()`, `radeon_add_common_modes()`.
- Detection functions per connector class: `radeon_lvds_detect()`, `radeon_vga_detect()`, `radeon_tv_detect()`, `radeon_dvi_detect()`, `radeon_dp_detect()`.
- Property handling: `radeon_connector_set_property()` and `radeon_lvds_set_property()` update encoder state and trigger modesets.
- Constructor entry points: `radeon_add_atom_connector()` and `radeon_add_legacy_connector()` wire helper funcs, DDC, AUX, polling mode, and exposed properties.

Dependencies:
- DRM connector/helper/probe APIs, EDID APIs, DP AUX registration, runtime PM, VGA switcheroo.
- Radeon-side helpers for HPD sensing, DDC probing, DP DPCD/sink type, external bridge setup, audio detection, and BIOS scratch register updates.
- Connector behavior is conditioned on ASIC generation macros such as `ASIC_IS_AVIVO`, `ASIC_IS_DCE*`.

Integration role:
- This is the display-facing glue between encoder objects, I2C/AUX transport, EDID state, user-facing DRM properties, and BIOS scratch bookkeeping.
- The add-connector functions are the handoff point from BIOS parsing/encoder discovery into DRM object registration.

Risks:
- Detection logic is heuristic-heavy: shared DDC lines, broken EDID, HPD-without-DDC retries, hardcoded BIOS EDID fallback, and analog load detect conflicts.
- There is an explicit comment that one `connector->dpms` read is not lock protected.
- Runtime PM failure paths can intentionally report disconnected, which affects behavior on PX/runpm systems.
- Property updates often infer “best” encoder dynamically; wrong encoder selection can misapply state.

Study notes:
- The file is organized by connector type, then by construction paths.
- `use_digital`, `shared_ddc`, `detected_by_load`, and `detected_hpd_without_ddc` are the key state bits for understanding DVI/DP behavior.
- Compare `radeon_add_atom_connector()` vs `radeon_add_legacy_connector()` to see which features exist only on newer BIOS paths.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_cs.c`
Purpose: Radeon command submission parser/validator/scheduler. It ingests userspace CS chunks, resolves relocations/BOs, validates memory placement, fills IBs, updates VM mappings when needed, synchronizes with existing reservations, and submits work to the chosen ring.

Important symbols/configuration:
- Priority bucketing: `RADEON_CS_MAX_PRIORITY`, `struct radeon_cs_buckets`, and helpers perform stable O(n) relocation ordering.
- Reloc validation: `radeon_cs_parser_relocs()` resolves GEM handles, computes priorities, sets allowed/preferred domains, handles UVD/AGP special cases, userptr restrictions, and dma-buf VRAM restrictions.
- Ring selection: `radeon_cs_get_ring()` maps userspace ring IDs plus priority to hardware ring indices.
- Parser setup/teardown: `radeon_cs_parser_init()` parses chunk headers/data from userspace; `radeon_cs_parser_fini()` adds fences on success and frees all parser-owned allocations.
- Submission paths: `radeon_cs_ib_fill()`, `radeon_cs_ib_chunk()` for non-VM, `radeon_cs_ib_vm_chunk()` plus `radeon_bo_vm_update_pte()` for VM-backed submission.
- Public ioctl: `radeon_cs_ioctl()` serializes against reset/exclusive state, runs the full parse/validate/submit path, then maps deadlock to GPU reset retry behavior.
- Packet utilities: `radeon_cs_packet_parse()`, `radeon_cs_packet_next_is_pkt3_nop()`, `radeon_cs_packet_next_reloc()`, `radeon_cs_dump_packet()` support low-level IB parsing.

Dependencies:
- DRM GEM/file APIs, TTM/BO reservation flow, dma-resv fencing, Radeon VM helpers, ring parsers/schedulers, reset logic, tracing.
- Userspace ABI structs come from `drm/radeon_drm.h`.
- Uses `copy_from_user()` throughout; some chunks are intentionally left in userspace until later (`CONST_IB`, non-AGP `IB`).

Integration role:
- This is the central KMS/DRM CS ABI implementation. It translates userspace command streams into validated IB submissions compatible with Radeon BO placement, sync, and VM rules.

Risks:
- Many early returns in reloc parsing occur after acquiring GEM references; cleanup relies on the outer parser teardown being reached.
- Domain validation is strict and security-sensitive; mistakes here can become memory placement or synchronization bugs.
- VM and non-VM paths diverge substantially, especially for ring support and const-IB handling.
- Packet parsing assumes relocation records are 4 dwords and depends on NOP packet conventions.

Study notes:
- The control flow is: `parser_init` -> `ib_fill` -> `parser_relocs` -> trace -> non-VM or VM submit -> `parser_fini`.
- The stable bucket sort matters because relocation order carries usage locality information.
- The successful teardown path intentionally reorders validated BOs by size before fence attachment to bias later eviction behavior.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_cursor.c`
Purpose: hardware cursor management for Radeon CRTCs. It handles cursor lock/unlock, visibility, movement, BO pinning, hotspot/size updates, and reset after modeset.

Important symbols/configuration:
- Register-family split is explicit in nearly every function: DCE4 (`EVERGREEN_*`), AVIVO (`AVIVO_*`), and legacy (`RADEON_*`).
- Locking and visibility: `radeon_lock_cursor()`, `radeon_hide_cursor()`, `radeon_show_cursor()`.
- Positioning: `radeon_cursor_move_locked()` computes origin clipping, CRTC-relative offsets, AVIVO-specific surface coordinates, and legacy double-scan adjustment.
- Public APIs: `radeon_crtc_cursor_move()`, `radeon_crtc_cursor_set2()`, `radeon_cursor_reset()`.

Dependencies:
- Radeon CRTC/device structures, register access macros, GEM/BO helpers (`drm_gem_object_lookup`, `radeon_bo_pin_restricted`, `radeon_bo_unpin`).
- Cursor state is stored in `struct radeon_crtc` fields such as `cursor_addr`, `cursor_bo`, `cursor_width/height`, `cursor_hot_*`, and `cursor_out_of_bounds`.

Integration role:
- Provides the DRM cursor hooks with hardware programming and lifetime management of the cursor BO.
- Interacts closely with modeset state because cursor coordinates depend on CRTC origin and active mode.

Risks:
- Pre-DCE6 AVIVO has special boundary rules; the code manually shrinks/hides the cursor near frame edges when multiple CRTCs are enabled.
- Legacy cursor addressing is limited to a 27-bit offset, enforced by pin restriction.
- `hot_x`/`hot_y` are applied directly to position recomputation; incorrect caller values can shift the visible cursor unexpectedly.
- Hide/show correctness depends on `cursor_out_of_bounds` and current `cursor_bo` state staying consistent.

Study notes:
- `radeon_cursor_move_locked()` is the core routine; everything else mostly sets up state around it.
- The cursor BO transition path is: lookup -> reserve -> pin -> lock cursor -> maybe recompute geometry -> show -> unlock -> unpin old BO.
- Hardware differences are simple to spot because each register write path is split by `ASIC_IS_DCE4()` / `ASIC_IS_AVIVO()`.
