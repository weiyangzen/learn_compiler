## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`

This chunk is a macro-only register-field map for AMD DCN 2.0 display hardware. It defines `__SHIFT` and `__MASK` constants for MMIO bitfields, with no executable logic. The visible portion covers three main hardware areas: `DC_PERFMON22` through `DC_PERFMON26`, DSC/DSCCIF/DSC_TOP blocks for DSC instances `2` through `5`, and `DMCUB_*` region/interrupt registers. The strong naming regularity suggests generated hardware definitions rather than hand-written code.

Important symbols and configuration are grouped by block:
- `DC_PERFMON{22..26}_*` macros define performance counter programming and readout fields: event selection, counted value type, increment mode, start/stop selectors, interrupt enable/status/ack, counter state, and split high/low counter values (`*_PERFMON_HI`, `*_PERFMON_LOW`, `*_CVALUE_*`).
- `DSC_TOP{2..5}_DSC_TOP_CONTROL` and `*_DEBUG_CONTROL` expose block clock enable/gating and debug mux selection.
- `DSCCIF{2..5}_DSCCIF_CONFIG{0,1}` configures DSC input-side parameters such as underflow recovery, input pixel format, bits per component, and picture dimensions.
- `DSCC{2..5}_DSCC_CONFIG*`, `*_PPS_CONFIG*`, `*_MEM_POWER_CONTROL`, error counters, and fullness-level registers describe the DSC encoder/compressor itself: slice geometry, buffer model sizing, PPS payload fields, rate-control thresholds, power state control, and error telemetry.
- `DMCUB_REGION*_*` and `DMCUB_INTERRUPT_*` macros define DMCUB address windowing and interrupt plumbing, including per-region base/top/offset fields, enable bits, and timer/inbox/outbox/GPINT/fault interrupt masks, acks, status, and type selection.

Dependencies and integration role are purely at the preprocessor/MMIO layer. These macros are meant to be consumed by AMD display driver code that packs/unpacks register fields when programming DSC engines, reading perf counters, or configuring the DMCUB microcontroller aperture and interrupts. This header does not show those call sites, so the integration surface visible here is naming and bit layout stability.

Risks in this area are mostly hardware-programming risks:
- The file is highly repetitive across instances (`2`-`5`, `23`-`26`), so copy/paste or generation errors would be hard to spot manually.
- Many registers are split across `LOW/HI`, status/ack, or base/top/offset pairs; misuse can silently target the wrong bits or wrong hardware instance.
- Some fields are dense protocol/config payloads (`PPS_CONFIG0`-`22`), where a wrong mask/shift would corrupt DSC capability/programming without obvious compile-time failure.
- DMCUB address fields use mixed low/high parts and enable bits, which is error-prone when reconstructing full addresses or region bounds.

Study notes:
- Read these macros as a schema, not logic: the useful unit is the register family, not individual defines.
- The DSC blocks repeat almost identically per instance; understanding one full set (`DSC_TOP2` / `DSCCIF2` / `DSCC2`) transfers directly to `3`-`5`.
- For perfmon, focus on the lifecycle sequence implied by names: select event/value type, arm run/stop conditions, observe state, then read `LOW/HI` and handle interrupt status/ack.
- For DMCUB, the visible chunk is about memory window descriptors and interrupt routing, not firmware behavior itself.
