## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/inc/dmub_cmd.h`
Purpose: master DMUB driver/firmware ABI header. It defines the packed mailbox, GPINT, shared-state, firmware-metadata, trace, boot-status, and ringbuffer contracts, with `DMUB_RB_CMD_SIZE == 64` and `union dmub_rb_cmd` / `union dmub_rb_out_cmd` as the top-level wire formats. Important symbols include `struct dmub_cmd_header`, `enum dmub_cmd_type`, `enum dmub_gpint_command`, `struct dmub_fw_meta_info`, `union dmub_fw_boot_status`, `union dmub_fw_boot_options`, the PSR/Replay/ABM/FAMS2/LSDMA/DPIA command payloads, and the inline `dmub_rb_*` helpers. Dependencies are Linux types/string/delay headers plus `atomfirmware.h` for VBIOS payload structs; integration-wise this is the single source of truth for all host<->DMUB messaging visible here. Main risks are ABI fragility from `#pragma pack`, bitfields, versioned/legacy/v1/v2 layouts, fixed 64-byte payload budgeting, and explicit “stable ID” comments that mean field/order reuse would break compatibility; study this file starting from `dmub_cmd_header`, command enums, then `union dmub_rb_cmd`, then the ringbuffer helpers at the end.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/inc/dmub_trace_buffer.h`
Purpose: defines a concrete DMUB trace buffer layout and trace-code enum for boot/perf events. Important symbols are `enum dmucb_trace_code`, `struct dmcub_trace_buf_entry`, `TRACE_BUF_SIZE`, `PERF_TRACE_MAX_ENTRY`, and `struct dmcub_trace_buf`; dependency is only `dmub_cmd.h`. Integration role is lightweight: it gives a fixed 1 KiB shared-memory format for trace consumers. Risks/study notes: `struct dmcub_trace_buf_entry` duplicates the name used conditionally in `dmub_cmd.h`, buffer sizing is compile-time and tight, and the enum-backed layout assumes consistent enum width.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/Makefile`
Purpose: build manifest for the DMUB service sources across ASIC generations. Important configuration is the `DMUB` object list, `AMD_DAL_DMUB = $(addprefix $(AMDDALPATH)/dmub/src/,$(DMUB))`, and appending that list into `AMD_DISPLAY_FILES`. Integration role is purely build-time wiring for the AMD display stack. Risk is manual drift: adding/removing ASIC support requires keeping this list synchronized with actual source/header coverage.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn20.c`
Purpose: DCN2.0 hardware backend for the generic DMUB service. It instantiates `dmub_srv_dcn20_regs` and implements framebuffer address translation, reset/reset-release, backdoor firmware load, command-window/mailbox/outbox setup, GPINT access, boot-option setup, and diagnostic capture. Dependencies are `dmub_srv.h`, `dmub_reg.h`, `dmub_dcn20.h`, ASIC offset/mask headers, and the register access macros; integration-wise this is the concrete `hw_funcs` implementation for a DCN2.0-class device. Risks/study notes: `dmub_dcn20_use_cached_inbox()` gates behavior on a firmware-version range, reset uses polling loops with no `udelay()`, CW4 programming switches between two address models, and `dmub_dcn20_get_diagnostic_data()` is a good map of which registers matter operationally.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn20.h`
Purpose: declares the DCN2.0 register inventory, field inventory, reg-table structs, and function prototypes used by `dmub_dcn20.c` and later ASIC variants. Important symbols are the `DMUB_COMMON_REGS()` / `DMUB_COMMON_FIELDS()` macro tables, `struct dmub_srv_common_regs`, and the exported prototypes such as reset/window/mailbox/GPINT helpers. Dependencies are `dmub_cmd.h` and a forward declaration of `struct dmub_srv`; integration role is to turn macro-generated register metadata into a reusable hardware abstraction surface. Risk/study notes: the macro tables are the real source of truth and must stay aligned with register access code; this header also declares `dmub_dcn20_use_cached_trace_buffer()` but no implementation is visible in this subset.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn21.c`
Purpose: DCN2.1 register-table specialization only. The only visible symbol is `dmub_srv_dcn21_regs`, built from the DCN2.1 offset/mask headers with the shared `DMUB_COMMON_REGS()` / `DMUB_COMMON_FIELDS()` lists. Integration role is to let higher-level code reuse DCN2.0 behavior with DCN2.1 register addresses. Risk/study note: there are no behavioral overrides here, so any DCN2.1-specific runtime differences must live outside this file.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn21.h`
Purpose: thin declaration wrapper for the DCN2.1 register table. It inherits all common definitions from `dmub_dcn20.h` and only exports `extern const struct dmub_srv_common_regs dmub_srv_dcn21_regs;`. Integration role is minimal and purely compile/link facing. Risk/study note: the visible design implies DCN2.1 is treated as register-compatible with the DCN2.0 helper surface.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn30.c`
Purpose: DCN3.0 hardware specialization for register metadata plus window/backdoor-load handling. Important symbols are `dmub_srv_dcn30_regs`, the local fb-base translators, `dmub_dcn30_backdoor_load()`, and `dmub_dcn30_setup_windows()`. Dependencies are the DCN3.0/sienna_cichlid headers plus `dmub_dcn20.h`; integration role is ASIC-specific programming of DMUB code/data windows, notably with the comment that CW2-CW7 use hardwired virtual addressing. Risks/study notes: it reuses `dmub_dcn20_use_cached_inbox()` for CW4 behavior, ignores `region6`, and provides no reset/mailbox/gpint functions here, so the effective backend is split across files.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn30.h`
Purpose: exports the DCN3.0 register table and the two visible DCN3.0-specific window-loading functions. It depends on `dmub_dcn20.h`, so integration is explicitly additive rather than standalone. Study note: the small API surface matches the implementation; anything else for DCN3.0 is inherited or defined elsewhere.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c`
Purpose: DCN3.0.1 register-table specialization only. The sole visible artifact is `dmub_srv_dcn301_regs`, generated from `dcn_3_0_1_*` and `vangogh_*` headers. Integration role is register remapping for another ASIC family while preserving the common DMUB service model. Risk/study note: with no behavioral code here, correctness depends on shared higher-level logic being valid for this ASIC.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.h`
Purpose: thin extern declaration for `dmub_srv_dcn301_regs`. It inherits common definitions from `dmub_dcn20.h`, so there is no new protocol or runtime surface here. Study note: this file is only build/link glue.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn302.c`
Purpose: DCN3.0.2 register-table specialization. Important symbol is `dmub_srv_dcn302_regs`, built from `dimgrey_cavefish_ip_offset.h` and `dcn_3_0_0_*` headers. Integration role matches the other minimal ASIC files: provide the right register map while reusing existing service behavior. Risk/study note: there are no local runtime guards or overrides in the visible code.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn302.h`
Purpose: extern declaration header for the DCN3.0.2 register table. It depends on `dmub_dcn20.h` and introduces no additional API. Study note: another purely declarative ASIC shim.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn303.c`
Purpose: DCN3.0.3 register-table specialization, structurally identical to the other thin ASIC variants. Visible content is `dmub_srv_dcn303_regs`, parameterized by `dcn_3_0_3_*` and `sienna_cichlid_*` headers. Integration role is still register remapping for the generic DMUB service. Risk/study note: same behavioral caveat as 301/302; only the register map differs in this subset.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn303.h`
Purpose: thin declaration wrapper exporting `dmub_srv_dcn303_regs`. It inherits from `dmub_dcn20.h`, confirming no visible runtime divergence at the header level. Study note: useful mainly as an ASIC identity marker for compile-time selection.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c`
Purpose: fuller DCN3.1 hardware backend with new register-table type, reset flow, mailbox/outbox setup, GPINT handling, boot options, capability checks, and diagnostics. Important symbols include `dmub_srv_dcn31_regs`, `REG_OFFSET_EXP`, `dmub_dcn31_reset()`, `dmub_dcn31_get_gpint_dataout()`, `dmub_dcn31_enable_dmub_boot_options()`, `dmub_dcn31_is_psrsu_supported()`, and `dmub_dcn31_should_detect()`. Dependencies are `dmub_srv.h`, `dmub_reg.h`, `dmub_dcn31.h`, DCN3.1.2/yellow_carp headers, and register macros; integration role is a newer-generation backend with expanded boot-option programming and more explicit interrupt/diagnostic support. Risks/study notes: reset has long microsecond polling loops and waits for PWAIT status, `setup_windows()` deliberately ignores `cw2`, boot-option bit packing is ABI-sensitive, and `is_hw_init()` requires both `DMCUB_ENABLE` and `scratch0.dal_fw`, which is stricter than the DCN2.0 path.
