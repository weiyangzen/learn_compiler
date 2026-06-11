## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/reg.h`

This chunk is a register-definition header for Realtek `rtw89` wireless hardware, focused on BE-generation MAC/PHY/RF blocks. It contains no executable logic, but defines MMIO/RF register addresses, bit masks, field masks, constants, and grouped enable/interrupt masks used by driver code to configure transmission, reception, response handling, calibration, power, coexistence, and diagnostics.

Important symbol families:

- `R_BE_*`: BE MAC register offsets, often with `_C1` companion addresses for CMAC1 / second core, e.g. `R_BE_TB_PPDU_CTRL`, `R_BE_RX_ERROR_FLAG`, `R_BE_RCR`.
- `B_BE_*`: bit or field masks for those registers, using kernel-style `BIT()` and `GENMASK()`.
- `_CLR` / `_SET` aggregate masks: prebuilt interrupt-mask values such as `B_BE_PTCL_IMR0_CLR`, `B_BE_RX_ERROR_FLAG_IMR_SET`, `B_BE_RESP_IMR_CLR`.
- `_V1` / `_BE4` variants: alternate register layouts or chip-generation-specific addresses/masks.
- `RR_*`: RF register addresses and RF bitfields for mode selection, channel/bandwidth setup, gain, PLL, IQK/DPK calibration, LOK, RX/TX analog controls.
- PHY/BB register groups: `R_NHM_*`, `R_IFS_*`, `R_EDCCA_*`, `R_CFO_*`, `R_TSSI_*`, `R_DACK_*`, `R_IQK_*`, `R_DPK_*`, etc.
- Power-control tables and bounds: `R_BE_PWR_BY_RATE`, `R_BE_PWR_LMT`, `R_BE_PWR_RU_LMT`, `R_BE_PWR_FORCE_*`.
- Response/CCA policy presets: `RESP_ACK_CFG_BE`, `RESP_RTS_CFG_BE`, `RESP_RTS_PUNC_CFG_BE`, `RESP_NORMAL_CFG_BE`, `RESP_NORMAL_PUNC_CFG_BE`.

Dependencies are implicit C preprocessor dependencies on Linux kernel bit helpers: `BIT()` and `GENMASK()`. The header also relies on driver convention: `R_*` names are register offsets, `B_*` names are masks, and numeric constants encode hardware-specific values. No structs, functions, includes, or type definitions are visible in this chunk.

Integration role: this file is the hardware ABI layer between higher-level `rtw89` driver logic and Realtek BE/AX silicon. Other driver modules likely use these constants with register read/write helpers to initialize MAC/PHY, configure channel/bandwidth, set TX power, manage RF calibration, enable RX filters, process interrupts, and tune coexistence with Bluetooth/LTE grants. Because these values map directly to hardware, correctness depends on exact offsets and bit positions.

Risks and sharp edges:

- Some names appear inconsistent or typo-like but may be ABI-preserving, e.g. `DOPPLEB_BE`, `UNSPUUORT`, `ADDR_CAM_SERCH_RANGE`, `TIMETOUT`.
- Several symbols alias the same register address with different semantic views, e.g. `R_DPD_CBW160_BE4` and `R_OOB_CBW20_BE4`, or path/register variants sharing addresses. Callers must use the correct mask for the active mode.
- `_CLR` and `_SET` masks are easy to misuse because hardware interrupt-mask polarity may not be obvious from the name alone.
- Chip variants are heavily interleaved (`_C1`, `_V1`, `_BE4`), so applying the wrong constant to a chip revision could silently corrupt unrelated fields.
- The chunk begins mid-definition (`ABORT_EN BIT(17)`), so nearby context is unavailable and should not be assumed.
- Large aggregate masks such as `0xFFFFFFFF`, `0x7FFFFFF8`, and composed `GENMASK()` fields are high-impact constants; mistakes affect interrupt behavior, power control, or RF calibration.

Study notes:

- Read this as a register map, not as control flow.
- Group symbols by subsystem: PTCL/TX/RX MAC, WMAC response, RMAC filtering, TX power/TSSI, RF registers, PHY/BB measurement, calibration.
- Pay attention to suffixes: `_C1` means a parallel core/register bank; `_V1` and `_BE4` indicate hardware-version-specific layouts.
- For code using these macros, verify that register width, mask width, and chip generation match before changing constants.
- For debugging hardware behavior, the most relevant visible groups are error/interrupt registers (`*_ERROR_FLAG*`, `*_IMR*`, `*_ISR*`), debug selectors (`R_BE_PTCL_DBG*`, `R_BE_DBGSEL_TRXPTCL`), and measurement counters (`NHM`, `IFS`, `EDCCA`).
