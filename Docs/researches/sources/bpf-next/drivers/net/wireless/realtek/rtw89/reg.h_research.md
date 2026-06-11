# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/reg.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/wireless/realtek/rtw89/reg.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/reg.h/chunk-c7d5f15e30d5-00001-of-00002_research.md` |
| 2 | 262144-395298 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/reg.h/chunk-c7d5f15e30d5-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c7d5f15e30d5-00001-of-00002`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/reg.h`

**Purpose**  
Partial register-definition header for the `rtw89` Realtek WLAN driver. This chunk is a dense hardware contract: numeric MMIO offsets (`R_*`) plus bit/mask encodings (`B_*`, constants) for MAC/DMAC/HCI/power/PHY/security/coexistence blocks. It covers at least two hardware families visible here: AX (`R_AX_*`, `B_AX_*`) and newer BE (`R_BE_*`, `B_BE_*`).

**Important symbols and configuration shape**  
The file is organized by macro families rather than C types or functions:
- `R_AX_*` / `R_BE_*`: register offsets.
- `B_AX_*` / `B_BE_*`: bit definitions and `GENMASK()` field masks.
- `*_V1`, `*_C1`, `*_SET`, `*_CLR`: silicon revision, CMAC1/band1 mirror, and prebuilt interrupt-mask values.
- Small enums/constants encode hardware choices, e.g. DMA modes, HCI selection, LTR timing indices, BT coexistence modes, page thresholds, bandwidth encodings.

Major visible register domains:
- System bring-up and power: `SYS_*`, `WLLPS`, `WLRESUME`, `IC_PWR_STATE`, watchdog blocks, efuse/XTAL/GPIO.
- HCI and DMA: `HAXI_*`, `HCI_FUNC_EN`, `HCI_FC_CTRL`, PCIe/USB/SDIO controls, MIO access windows.
- DMAC/DLE memory managers: `DLE_EMPTY*`, `WDE_*`, `PLE_*`, page/quota registers, queue error IMRs/ISRs.
- Dispatcher and packet routing: host/CPU/other dispatcher error blocks, forwarding controls, CPU queue ops.
- Wireless MAC blocks: `CMAC_FUNC_EN`, `CK_EN`, `WMAC_RFMOD`, scheduler, TSF/TBTT/beacon/MBSSID, TX/RX/TMAC/RMAC/PTCL control and error reporting.
- Security engine: `SEC_*`, CAM access, TX/RX hang flags.
- Coexistence and LTE/BT/PTA: `BTC_*`, `GNT_*`, `TDMA_MODE`, LTE SW config.
- Power/rate/path control: TX power tables/limits, path-combination registers, CSI/BF controls.
- BE-only additions include MLO/PLRLS/data-CPU paths, expanded watchdogs, and wider dispatcher/HAXI/CMAC feature sets.

**Dependencies**  
This header depends on Linux kernel bitfield helpers/macros visible by usage:
- `BIT()`, `GENMASK()`, `u32_encode_bits()`
- GNU statement-expression style appears in `B_AX_PTCL_DBG_INFO_MASK_BY_PORT(port)`, so consumers rely on kernel/GCC-compatible compilation.
No structs or inline helpers are visible in this chunk; consumers must know register semantics elsewhere.

**Integration role**  
This file is a shared low-level vocabulary for:
- power sequencing and firmware download logic,
- HCI bus setup for PCIe/USB/SDIO,
- queue/page allocator configuration in DMAC,
- interrupt mask programming and fault handling,
- CMAC/RMAC/TMAC/PTCL runtime control,
- security CAM programming,
- coexistence/PTA arbitration,
- per-chip/per-revision conditionals.

The mirrored address sets (`*_C1`, CMAC1/band1) and AX/BE split strongly suggest upper-layer code selects macros by chip generation/band instance and writes raw MMIO through common register-access helpers.

**Risks and maintenance concerns**  
- This header is alias-heavy: the same offsets are sometimes named for different functional views, so misuse can happen if caller context is wrong.
- Revision skew is significant: `*_V1`, AX vs BE, and BE-only expansions mean using the wrong mask on the wrong chip can silently program unrelated bits.
- Prebuilt IMR masks (`*_SET`, `*_CLR`) embed policy, not just layout; they are easy to cargo-cult without understanding which faults should actually be enabled.
- Duplicated names with slightly different meanings exist across generations (`HCI_FUNC_EN`, `WDE_ERR_IMR`, `PLE_ERR_IMR`, `SEC_*`), so grepping by suffix alone is error-prone.
- The chunk ends mid-definition (`B_BE_RANDOM_GEN_CMD_`), so this is not a complete view of the file.

**Study notes**  
A useful reading strategy is by subsystem, not by file order:
1. Start with `SYS_*`, `WCPU_FW_CTRL`, and `HCI_*` to understand reset, clocks, firmware, and bus mode.
2. Then map DMAC flow: `DMAC_FUNC_EN` -> dispatcher IMRs -> `WDE_*`/`PLE_*` page managers -> CPU queue ops.
3. Read CMAC/PTCL/RMAC/TMAC blocks together; many error registers mirror the transmit/receive datapath stages.
4. Treat AX and BE as related but distinct register maps; BE adds MLO, extra CPUs, and more granular fault domains.
5. Track paired register patterns: `IMR`/`ISR`, `*_CTRL`/`*_INFO`, `*_CFG`/`*_STATUS`, and `*_SET`/`*_CLR`.

### Chunk 2: `chunk-c7d5f15e30d5-00002-of-00002`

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
