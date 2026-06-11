## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.2.0 register field shift/mask header. It does not contain functions or data structures; it provides C preprocessor constants for bitfield extraction and programming of display-engine MMIO registers. The visible portion starts mid-definition in `DC_PERFMON1_*` and ends mid-definition in `DIG_INTERRUPT_DEST`, so this is only a partial view.

Important symbol groups visible here:

- `DC_PERFMON1_*` and `DC_PERFMON2_*`: performance monitor control, counter state, interrupt status/ack, counter high/low value fields, event select, counted-value type, run-enable, restart, active, clock enable, and counter-off interrupt controls.
- `DOMAIN*_PG_CONFIG` / `DOMAIN*_PG_STATUS`: display power-gating domain controls for domains `0-3`, `16-19`, and `22-26`, including force-on, gate request, desired power state, and PG FSM status.
- `DCPG_INTERRUPT_STATUS*`, `DCPG_INTERRUPT_CONTROL_*`, `DCPG_INTERRUPT_DEST*`: power-gating interrupt status, clear/mask, and routing fields for domain power-up/down events.
- `DMU_*`, `ZSC_*`, `LONO_*`: DMU clock/power/deep-sleep controls, SMU/DMCUB interrupt messaging, Z-state/SOC access/fence status, and clock-gating delay controls.
- `DISP_INTERRUPT_STATUS` through `DISP_INTERRUPT_STATUS_CONTINUE25`: a chained interrupt-status map for display interrupts across OPTC/OTG, DIG, HPD/AUX/I2C, HUBP/HUBBUB, DPP, WB, DSC, DMCUB, MMHUBBUB, DCPG, audio, perfmon, and error/fault events. The `*_CONTINUE*` bits indicate continuation registers.
- `*_INTERRUPT_DEST`: interrupt destination/routing masks for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP, MPC, OPP, OPTC, OTG0-OTG5, and DIG-related events.

Dependencies are purely preprocessor-level: consumers need matching register-address definitions elsewhere, plus driver helper macros that combine `__SHIFT` and `_MASK` constants to read/write fields. This file contributes ABI-adjacent hardware interface knowledge: incorrect values affect MMIO programming, interrupt routing, power gating, and display timing behavior.

Integration role: this header is part of AMDGPU DRM display ASIC register support. It lets typed driver code avoid hard-coded bit positions when configuring DCN 4.2.0 display blocks, performance counters, DMU/DMCUB messaging, interrupt handling, and power-management domains.

Risks and study notes:

- Treat these constants as hardware contract data, not normal hand-maintained logic.
- Many fields are repeated by instance number; copy/paste or generation errors can silently misroute interrupts or touch the wrong domain.
- `L`-suffixed masks are 32-bit-looking values but may be signed `long` depending on platform; consumers should use appropriate unsigned register types.
- Several interrupt chains use high bit `0x80000000L` as a continuation marker, so interrupt walkers must honor continuation semantics.
- This chunk is incomplete at both ends; do not assume full file coverage or complete `DIG_INTERRUPT_DEST` definitions from this view alone.
