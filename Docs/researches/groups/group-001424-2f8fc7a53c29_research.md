## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn10/dcn10_hubp.c`
- Purpose: baseline DCN1.0 HUBP implementation that programs surface addresses, tiling, DCC, requestor/deadline registers, VM apertures, cursor state, blanking, and readback; `dcn10_hubp_construct` binds this logic into `hubp_funcs`.
- Important symbols: `hubp1_program_surface_flip_and_addr`, `hubp1_program_surface_config`, `hubp1_program_requestor`, `hubp1_program_deadline`, `hubp1_read_state[_common]`, cursor helpers, and `dcn10_hubp_funcs`. Register access is abstracted through `REG_*`/`REG_SET`/`REG_UPDATE` macros plus `hubp_regs`/`hubp_shift`/`hubp_mask`.
- Dependencies/integration: consumes shared display-model structs (`_vcs_dpi_display_*`), plane/tile/DCC/cursor types from the DC layer, and low-level helpers from `dm_services.h`, `dce_calcs.h`, `reg_helper.h`, `basics/conversion.h`. This is the reusable core later DCN generations selectively inherit.
- Risks/study notes: heavy reliance on write ordering and exact register encodings; several paths silently `break` on zero addresses; format handling is table-like and easy to desync from hardware definitions; `hubp1_is_flip_pending` uses both `SURFACE_FLIP_PENDING` and earliest-in-use address comparison, so pending-flip behavior is not just a single status bit.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn10/dcn10_hubp.h`
- Purpose: declares the DCN1.0 HUBP object model plus the large register/mask/shift macro layer that lets generic C code address per-instance hardware blocks.
- Important symbols/configuration: `HUBP_REG_LIST_DCN10`, `HUBP_COMMON_REG_VARIABLE_LIST`, `HUBP_MASK_SH_LIST_DCN10`, `DCN_HUBP_REG_FIELD_LIST`, `struct dcn_mi_registers`, `struct dcn_mi_shift`, `struct dcn_mi_mask`, `struct dcn_hubp_state`, and `struct dcn10_hubp`.
- Dependencies/integration: includes `hubp.h` and depends on external `SRI`/`SR` register-address macros plus many shared enum/struct definitions referenced by the function prototypes. The header is the ABI between ASIC-specific register tables and the common implementation in `dcn10_hubp.c`.
- Risks/study notes: macro volume is the main maintenance hazard; there are visible compatibility aliases/typos such as `PREFETCH_SETTINS` vs `PREFETCH_SETTINGS` and `CURSOR_SETTINS` vs `CURSOR_SETTINGS`, which explains runtime fallback checks in the C file.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn20/dcn20_hubp.c`
- Purpose: DCN2.0 HUBP specialization extending DCN1.0 with updated VM aperture programming, DMData support, triple buffering/GSL controls, cursor offload-aware state caching, and DML validation logging.
- Important symbols: `hubp2_set_vm_system_aperture_settings`, `hubp2_setup[_interdependent]`, `hubp2_program_surface_flip_and_addr`, `hubp2_enable_triplebuffer`, `hubp2_dmdata_*`, `hubp2_cursor_set_*`, `hubp2_validate_dml_output`, and `dcn20_hubp_funcs`.
- Dependencies/integration: reuses DCN1 helpers (`hubp1_*`, `min_set_viewport`) while switching to `dcn_hubp2_registers`/masks/shifts from the DCN2 header. It also depends on the logging path via `DC_LOG_DEBUG` for runtime comparison of programmed vs expected DML outputs.
- Risks/study notes: DCN2 changes semantics in a few non-obvious places: VM aperture low/high now use packed `[48:18]` registers, `set_blank_regs` forces `HUBP_TTU_DISABLE=0`, cursor programming is skipped when `cursor_offload` is enabled, and validation code is verbose but observational only.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn20/dcn20_hubp.h`
- Purpose: defines DCN2.x register inventory and field metadata, adding DMData, flip-control2, extra TTU/flip registers, VMID programming, and later-generation extension slots on top of DCN1 base definitions.
- Important symbols/configuration: `HUBP_REG_LIST_DCN2_COMMON`, `HUBP_REG_LIST_DCN20`, `HUBP_MASK_SH_LIST_DCN20`, `DCN2_HUBP_REG_COMMON_VARIABLE_LIST`, `DCN401_HUBP_REG_COMMON_VARIABLE_LIST`, `DCN2_HUBP_REG_FIELD_VARIABLE_LIST`, and `struct dcn20_hubp`.
- Dependencies/integration: includes `../dcn10/dcn10_hubp.h` and deliberately layers register-field supersets so DCN2/2.1/3.x/4.x can share one register-struct family (`dcn_hubp2_registers`, shift, mask).
- Risks/study notes: this header is effectively the compatibility spine for several generations, so small field-list changes can affect unrelated ASICs; the common-variable lists include many registers not used by `dcn20_hubp.c` itself but consumed by newer implementations.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn201/dcn201_hubp.c`
- Purpose: DCN2.01 variant with a narrower feature set than full DCN2.0; it mixes DCN1 and DCN2 helpers and customizes requestor programming to skip PTE-related fields.
- Important symbols: `hubp201_program_surface_config`, `hubp201_program_requestor`, `hubp201_setup`, `dcn201_hubp_funcs`, and `dcn201_hubp_construct`.
- Dependencies/integration: borrows most behavior from `hubp1_*` and `hubp2_*`; notable reuse includes DCN2 DMData/triple-buffer helpers while keeping DCN1 flip, blank, cursor position, and clear-tiling paths.
- Risks/study notes: this file is mostly composition glue, so the main thing to study is which generation’s helper each function pointer selects; `hubp201_program_surface_config` intentionally omits rotation programming, and `hubp201_program_requestor` programs only 5 fields in each request-size register block.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn201/dcn201_hubp.h`
- Purpose: declares the reduced DCN201 register map and per-instance object used by `dcn201_hubp.c`.
- Important symbols/configuration: `HUBP_REG_LIST_DCN201`, `HUBP_MASK_SH_LIST_DCN201`, `DCN201_HUBP_REG_VARIABLE_LIST`, `DCN201_HUBP_REG_FIELD_VARIABLE_LIST`, and `struct dcn201_hubp`.
- Dependencies/integration: includes both DCN10 and DCN20 headers because the implementation is a hybrid; its register/mask lists are a subset of the richer DCN2 definitions.
- Risks/study notes: compared with DCN20, VM system aperture default registers and several extended controls are absent from the visible list, matching the lighter implementation and making helper reuse selection important.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn21/dcn21_hubp.c`
- Purpose: DCN2.1 HUBP adds host-VM deadline workarounds, a more structured surface-flip path, optional DMUB-assisted video flips, and an initialization chicken-bit for a documented ECO fix.
- Important symbols: `apply_DEDCN21_142_wa_for_hostvm_deadline`, `hubp21_program_deadline`, `hubp21_program_requestor`, `hubp21_program_surface_flip_and_addr`, `dmcub_PLAT_54186_wa`, `hubp21_init`, and `dcn21_hubp_funcs`.
- Dependencies/integration: builds on DCN2 helpers, uses `dc_dmub_srv.h` and `dc_wake_and_execute_dmub_cmd` for the `PLAT_54186` workaround, and consumes debug flags via `hubp->ctx->dc->debug.enable_dmcub_surface_flip`.
- Risks/study notes: the deadline workaround intentionally only writes “more aggressive” values when new values are smaller, so register read-modify-write semantics matter; the DMUB flip path is only used for video-progressive surfaces and can diverge from direct register programming if command format changes.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn21/dcn21_hubp.h`
- Purpose: declares DCN2.1-specific register additions for extra flip/vblank VM deadline fields and the HUBP wrapper struct.
- Important symbols/configuration: `HUBP_REG_LIST_DCN21`, `HUBP_MASK_SH_LIST_DCN21[_COMMON]`, `struct dcn21_hubp`, and prototypes for `apply_DEDCN21_142_wa_for_hostvm_deadline`, `hubp21_program_deadline`, and `hubp21_program_requestor`.
- Dependencies/integration: extends the DCN2 common register model with `FLIP_PARAMETERS_3..6`, `VBLANK_PARAMETERS_5..6`, and `VM_GROUP_SIZE`, which the C file uses for host-VM deadline handling and requestor programming.
- Risks/study notes: the struct carries `PLAT_54186_wa_chroma_addr_offset`, but the visible C file does not use it; that suggests either forward compatibility or dead state worth checking elsewhere.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn30/dcn30_hubp.c`
- Purpose: DCN3.0 HUBP evolves the DCN2 path with RGBEA/stereo-alpha address handling, newer tiling/DCC programming, DMData VM deadlines, richer state dump support, and updated init/setup wiring.
- Important symbols: `hubp3_program_surface_flip_and_addr`, `hubp3_program_tiling`, `hubp3_dcc_control[_sienna_cichlid]`, `hubp3_program_surface_config`, `hubp3_program_deadline`, `hubp3_read_state`, `hubp3_read_reg_state`, `hubp3_setup`, and `dcn30_hubp_funcs`.
- Dependencies/integration: directly reuses DCN20/DCN21 helpers (`hubp2_*`, `hubp21_program_requestor`, `hubp1_*`) while targeting the larger DCN2-style register struct. `hubp3_read_reg_state` is effectively a raw register snapshot facility for debugging/validation.
- Risks/study notes: flip programming now supports `PLN_ADDR_TYPE_RGBEA` and stereo alpha planes, so address-field pairing is more complex; immediate flips skip VMID programming; DCC control semantics changed from boolean independent-64B blocks to explicit block-size fields, which is easy to mishandle when comparing against older generations.
