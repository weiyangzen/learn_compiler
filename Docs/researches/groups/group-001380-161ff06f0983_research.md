## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table.c`
Legacy ATOMBIOS command dispatcher for DAL/DC BIOS operations. `dal_bios_parser_init_cmd_tbl()` probes command-table revisions via `amdgpu_atom_parse_cmd_header()` and installs version-specific handlers into `bp->cmd_tbl`; the visible implementations cover DIG encoder/transmitter control, pixel clock programming, spread spectrum, PLL adjustment, CRTC source/timing/enable, DAC control, external encoder control, display power gating, and DCE clock programming. Core dependencies are `amdgpu_atom_execute_table()`, ATOM parameter structs/macros from `atom.h`, and conversion callbacks in `bp->cmd_helper`; integration-wise this is the translation layer from DAL abstractions (`bp_*` structs/enums) to firmware ABI payloads. Main risks are heavy revision coupling, pervasive unit/endian conversions (`KHz` vs `10KHz`, `100Hz`, `cpu_to_le*`), frequent null/unsupported handler installs, and several fragile code paths that assume valid enums or use `BREAK_TO_DEBUGGER()` instead of graceful failure.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table.h`
Declares the legacy `struct cmd_tbl` vtable used by `bios_parser` to issue BIOS commands after runtime revision selection. Important symbols are the function-pointer slots for encoder, transmitter, clock, timing, DAC, power-gating, and DCE-clock operations plus `dal_bios_parser_init_cmd_tbl()`. Its role is pure interface glue between parser code and ASIC/version-specific implementations; the main study point is that unsupported commands are represented by `NULL` slots, so callers must tolerate sparse capability.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table2.c`
Newer firmware-parser command layer for ATOM master table v2.1 style layouts, with optional DMUB offload paths. It keeps the same general pattern as `command_table.c` but uses `GET_INDEX_INTO_MASTER_TABLE(...)`, newer payload structs, and `dc_wake_and_execute_dmub_cmd()` fast paths for DIG encoder/transmitter control, pixel clock, power gating, LVTMA control, and some clock info queries; `dal_firmware_parser_init_cmd_tbl()` installs only the subset supported here. Integration is broader because it touches `dc`, `dc_dmub_srv`, ACPI PHY-transition handling, and link state (`get_link_by_phy_id()`); notable risks are fallback handlers that return failure unless DMUB mode is enabled, a visible TODO stub for external encoder control, and tight ABI dependence on DMUB/ATOM payload packing.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table2.h`
Declares the newer firmware-parser `struct cmd_tbl`, extending the legacy surface with `get_smu_clock_info` and `enable_lvtma_control`. It is the interface paired with `command_table2.c`, and its slots reflect the reduced/newer command set actually wired for DCN-era firmware. Study note: it reuses the same `struct cmd_tbl` tag name as the legacy header, so correctness depends on build/include separation rather than type names.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table_helper.c`
Shared translation helpers from DAL enums/IDs into ATOMBIOS values for the legacy command path. Key functions are DCE-version helper-table selection (`dal_bios_parser_init_cmd_tbl_helper()`), controller/transmitter/encoder/clock-source conversion helpers, `dal_cmd_table_helper_assign_control_parameter()`, and `engine_bp_to_atom()`. This file is the normalization layer that lets command-table code stay revision-agnostic; risks are defaulting to debugger breaks or sentinel outputs on bad enums, and version tables exposing only the conversions a given ASIC path actually supports.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table_helper.h`
Public declarations for the legacy helper layer plus includes for DCE-specific helper providers and the shared helper-struct definition. Its main integration role is to let parser construction pick a helper vtable by `enum dce_version`. The main study note is that many conversions are indirect through `struct command_table_helper`, not called directly.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table_helper2.c`
Newer helper-table selector for command-table v2 / DCN-era firmware paths. It extends DCE-version coverage up through multiple `DCN_VERSION_*` values and reimplements only the smaller conversion subset needed by the newer command tables (`controller_id`, transmitter, encoder mode/id, ref-clk-source). Risk-wise, unsupported/unknown versions still return the DCE112 table while reporting `false`, so callers must interpret both the helper pointer and the boolean.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table_helper2.h`
Declarations for the newer helper selection API and conversion helpers, wired to `command_table_helper2_dce112.h` rather than the legacy DCE112 header. It exists to keep the newer parser stack separate from the older helper namespace. Study note: like the `.c` file, this is a parallel API surface, not a superset of the legacy header.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table_helper_struct.h`
Defines the central `struct command_table_helper` vtable used by both parser stacks. Important slots cover controller/engine/clock/HPD/PHY/DIG-mode translation, power-gating action mapping, clock-type mapping, and color-depth mapping; many implementations intentionally leave some slots `NULL`. Integration role is critical: command-table code assumes the selected helper table matches the ATOM command revisions the ASIC will use, so mismatched helper selection can become a runtime null-call hazard.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/dce110/command_table_helper_dce110.c`
DCE110-specific helper-table implementation for legacy command tables. Compared with DCE60/80, it changes DIG mode/HPD mappings, treats DIG FE selection as manually programmed (`dig_encoder_sel_to_atom()` always `0`), and supports newer clock-source encodings like DFS/DP DTO/VCE. Its function table deliberately leaves several generic legacy callbacks `NULL` (`assign_control_parameter`, `transmitter_bp_to_atom`, `clock_source_id_to_ref_clk_src`), so the surrounding command-table revision logic must avoid older command payloads on this path.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/dce110/command_table_helper_dce110.h`
Minimal declaration header exposing `dal_cmd_tbl_helper_dce110_get_table()`. It is build glue for the DCE110 helper implementation. No logic here; study focus is just how the DCE-specific helper tables are registered.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/dce112/command_table_helper2_dce112.c`
DCE112/DCN-capable helper table for the newer parser stack. It maps combo-PLL/DCN clock-source enums, V6 DIG/HPD encodings, display-clock types, and deep-color ratios for pixel clock v7 style payloads; the exported table is what `dal_bios_parser_init_cmd_tbl_helper2()` returns for DCE112 and many DCN versions. Main risk is that it still reuses some legacy generic helpers (`engine_bp_to_atom`, `phy_id_to_atom`, `clock_source_id_to_atom_phy_clk_src_id`) while leaving other slots `NULL`, so command support is intentionally narrow.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/dce112/command_table_helper2_dce112.h`
Declaration header for `dal_cmd_tbl_helper_dce112_get_table2()`. This is the newer-parser counterpart to the legacy DCE112 helper header. No behavior beyond providing the symbol boundary.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/dce112/command_table_helper_dce112.c`
Legacy-parser DCE112 helper implementation. Functionally close to the helper2 variant, but it uses the legacy controller/encoder conversion helpers and fills the legacy helper-table symbol `dal_cmd_tbl_helper_dce112_get_table()`. The key study point is that DCE112 has both legacy and newer helper tables, with nearly duplicated logic but different entrypoints and minor type wiring.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/dce112/command_table_helper_dce112.h`
Declaration header for the legacy DCE112 helper table getter. It exists so the legacy parser path can select this implementation by DCE version. No substantive logic.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/dce60/command_table_helper_dce60.c`
DCE6/SI helper-table implementation for legacy command tables. Unlike newer helpers it fully populates older conversion callbacks such as `assign_control_parameter`, `transmitter_bp_to_atom`, `clock_source_id_to_ref_clk_src`, and nonzero DIG FE selection, matching the older ATOM command payloads used by SI-era BIOS tables. Risks are the many default/fallback mappings on invalid enums and the strong assumption that older ASICs still use V5 transmitter encodings consistently.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/dce60/command_table_helper_dce60.h`
Declaration header for the DCE60 helper-table getter. Pure interface glue. Its only practical role is enabling conditional SI support under `CONFIG_DRM_AMD_DC_SI`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/dce80/command_table_helper_dce80.c`
DCE8 helper-table implementation, very close to DCE60 but with AMD-authored copyright/origin and the same older-style fully populated helper slots. It is the default helper for DCE8.x paths and supplies the legacy callbacks needed by `command_table.c` revision branches using V5 transmitter/DIG programming. Study note: this near-duplication with DCE60 is deliberate hardware-family specialization, not shared common code.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/dce80/command_table_helper_dce80.h`
Declaration header for the DCE80 helper-table getter. This is a simple symbol export used by the generic helper selector. No runtime behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/Makefile`
Build manifest for the display clock-manager subtree. It appends common `clk_mgr.o`, then DCE-family object sets unconditionally, and DCN-family object sets only under `CONFIG_DRM_AMD_DC_FP`; the naming shows the directory-to-ASIC-family partitioning (`dce100`, `dce110`, `dce112`, `dce120`, `dcn10`...`dcn42`). Integration-wise this is the source-of-truth for which clock-manager implementations participate in the AMD display build, so mismatches here directly change platform coverage.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/clk_mgr.c`
Top-level clock-manager factory and shared helpers. `dc_clk_mgr_create()` selects a concrete constructor by `chip_family` and sometimes `hw_internal_rev`/`dce_version`; `dc_destroy_clk_mgr()` dispatches matching teardown for some families, while `clk_mgr_helper_get_active_display_cnt()`, `clk_mgr_helper_get_active_plane_cnt()`, and optimized-power-state entry/exit manage common state and eDP PSR/replay coordination. Risks include visible constructor asymmetry in some branches returning a zeroed base without an obvious constructor, and destroy-side assumptions that one destroy routine is compatible with multiple constructors.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce100/dce_clk_mgr.c`
Base DCE clock-manager implementation shared by DCE6/8-era families. Important logic includes max-clock state tables, DENTIST divider math, DP refclk adjustment for spread spectrum, deriving required power states from context bandwidth and pixel clocks, BIOS display-clock programming through `program_display_engine_pll`, and integrated-info / SS parsing from VBIOS. This file is the policy bridge between display bandwidth state and BIOS/pplib clock programming; main risks are pervasive clock-unit thresholds and fallback constants, plus SS parsing order that can overwrite DP refclk behavior based on whichever BIOS SS entry succeeds.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce100/dce_clk_mgr.h`
Header for the shared DCE clock-manager helpers and constructors. It exposes reusable primitives such as `dce_get_required_clocks_state()`, `dce_set_clock()`, SS helpers, divider math, and constructors used by later DCE-family managers. Integration note: later managers inherit behavior by calling `dce_clk_mgr_construct()` and then overriding only policy pieces.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce110/dce110_clk_mgr.c`
DCE110 specialization over the shared DCE base. Key additions are `dce110_fill_display_configs()`, `dce11_pplib_apply_display_requirements()`, a DCE110-specific max-clock table, and `dce11_update_clocks()` which applies a 15% display-clock patch when DFS bypass is inactive before requesting pplib power levels and reprogramming dispclk. Visible risks: `line_time_in_us` is derived from `context->streams[0]` rather than the chosen stream when updating `crtc_index`, and `clk_mgr_base->clks.dispclk_khz` is set to the patched request rather than the actual returned clock value.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce110/dce110_clk_mgr.h`
Header exporting the DCE110 constructor plus shared display-config helpers. Its role is to let newer DCE managers reuse DCE11 display-requirement logic. No hidden behavior, but these helpers are central to pplib coordination.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce112/dce112_clk_mgr.c`
DCE112/VI-era clock-manager specialization. It switches display-clock programming to BIOS `set_dce_clock`, separates helpers for dispclk vs dprefclk programming, uses a larger max-clock table, and reuses DCE11 pplib display-requirement logic in `dce112_update_clocks()`. Main risks are the same 15% patched-dispclk workaround, plus suspicious `USE_GENLOCK_AS_SOURCE_FOR_DPREFCLK` checks against `CLOCK_SOURCE_COMBO_DISPLAY_PLL0` even though the visible code sets `pll_id = CLOCK_SOURCE_ID_DFS`, making that flag path effectively dead here.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce112/dce112_clk_mgr.h`
Header exporting DCE112 constructor and its clock-programming helpers. It is the interface used by DCE120 and possibly other code that wants direct dispclk/dprefclk programming. Study point: unlike DCE100/DCE110 headers, this one exposes separate helper entrypoints for clock subtypes.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce120/dce120_clk_mgr.c`
DCE120/121 specialization built on DCE112 behavior. It adds a new max-clock table, changes DP refclk defaults, introduces `dce121_clock_patch_xgmi_ss_info()` to reuse spread-spectrum fields for xGMI/WAFL cases, and updates clocks via `dm_pp_apply_clock_for_voltage_request()` for both display and PHY clocks rather than only a coarse power-state request. Integration-wise this is where AI-family clock policy starts coupling display clocks with xGMI state; risk is that SS adjustment semantics now affect display-clock voltage requests as well, which is correct only if the xGMI workaround assumptions hold.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dce120/dce120_clk_mgr.h`
Header declaring DCE120 and DCE121 constructors. It is a thin interface layer for AI-family clock-manager instantiation. No logic beyond exposing the family split between generic DCE120 and xGMI-aware DCE121.
