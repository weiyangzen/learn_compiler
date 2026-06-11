## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

Partial generated-style C header defining shift and mask macros for AMD DCN 3.2 ASIC PHY registers. The visible chunk is purely preprocessor data: no functions, structs, includes, or executable logic. It starts mid-definition and ends mid-definition, so the file-level guard/includes and surrounding register families are not visible here.

Purpose: provide bitfield metadata for 16-bit PHY/control registers. Each register field is represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, with masks using `L` integer suffixes. Most fields are single-bit controls or status flags, with repeated packed fields at offsets `0x0`, `0x4`, `0x8`, etc.

Important visible register groups include:

- `C20_PHY_CR4_RAWLANEAON2_DIG_RX_*`: lane AON2 RX adaptation/control, CDR detector, signal-detect filtering, RX override/input/output, and PMA override fields.
- `C20_PHY_CR4_RAWLANEAON3_DIG_TX_*`: TX firmware states, SRAM recovery, startup/continuous algorithm skip controls, fast flags, lane mode, DCC calibration values, per-bank MPLLA/MPLLB calibration state, and TX disable/status fields.
- `C20_PHY_CR4_RAWLANEAON3_DIG_RX_*`: RX startup calibration/adaptation skip controls, fast flags, VDAC/IDAC offsets, DFE/DCC/IQ calibration data, banked adaptation values, CDR/sigdet controls, RX override/input/output status.
- `C20_PHY_CR4_LANEX_DIG_ASIC_*`: lane-level ASIC-facing override and status fields for TX/RX loopback, transceiver mode, TX request/reset/rate/width/equalization, power state, and calibration status.
- `C20_PHY_CR4_LANEX_DIG_TX_PWRCTL_*`: TX power-state definitions for `P0`, `P0S`, `P1`, `P2`, power-up timing registers, TX power-control/status, DCC control/status, statistics counters, clock alignment, LBERT pattern/test controls, and TX FIFO controls.
- `C20_PHY_CR4_LANEX_DIG_ANA_XF_TX_*`: digital-to-analog TX interface override/status fields for clocks, resets, reference generation, VCM hold, voltage regulator controls, data rate, RX detect, equalization, termination, DCC calibration, and analog status inputs.

Dependencies are only implicit C preprocessor usage in this visible chunk. No helper macros are referenced here, but these definitions are meant to be paired with register addresses and read/modify/write code elsewhere. The visible constants encode a hardware programming interface, so correctness depends on exact shift/mask alignment.

Risks: this file is highly repetitive and likely generated; manual edits are error-prone. Many masks cover reserved bits, and consumers must avoid writing reserved fields unless the hardware spec requires it. Several override registers pair a value bit/field with an `*_OVRD_EN` enable bit; setting one without the other may have no effect or unintended effect. The chunk is partial, so nearby definitions may complete or contextualize the register map.

Study notes: read macro names from right to left: block/register, field, then `SHIFT` or `MASK`. Banked names such as `BANK_0` through `BANK_3` repeat the same layout for calibration/adaptation banks. `FULL_RATE`/`HALF_RATE`, `CM_VAL`/`DIFF_VAL`, and `*_DONE` flags mark calibration data/status patterns. `OVRD_IN`, `OVRD_OUT`, `ASIC_IN`, and `ASIC_OUT` distinguish forced control paths from observed/status paths.
