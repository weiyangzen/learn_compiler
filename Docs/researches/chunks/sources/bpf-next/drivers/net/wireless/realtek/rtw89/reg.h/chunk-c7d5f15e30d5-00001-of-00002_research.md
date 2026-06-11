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
