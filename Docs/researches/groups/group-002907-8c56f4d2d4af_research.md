## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_rfk_table.c`

- Purpose: data-only RF calibration table source for the RTW8852C wireless chip. It encodes register/RF write sequences as `static const struct rtw89_reg5_def[]` arrays, then exposes each sequence through `RTW89_DECLARE_RFK_TBL(...)`.
- Important symbols:
  - Calibration groups are clearly segmented by name: `dack_*` (DAC calibration/reset/reload), `drck_*`, `iqk_*`, `dpk_*`, and many `tssi_*` tables.
  - Table entry macros indicate operation type:
    - `RTW89_DECL_RFK_WM(addr, mask, val)`: masked register write.
    - `RTW89_DECL_RFK_WRF(path, reg, mask, val)`: RF-path register write.
    - `RTW89_DECL_RFK_DELAY(n)`: timing delay in sequence.
    - `RTW89_DECLARE_RFK_TBL(name)`: publishes a `struct rtw89_rfk_tbl` wrapper for the array.
  - Path/band specialization is explicit in naming: `_a`/`_b` for RF path A/B, `_2g`/`_5g`/`_6g` for band-specific tuning, `s0`/`s1` for stream/path-specific DACK setup.
- Dependencies/configuration:
  - Sole direct include is `rtw8852c_rfk_table.h`; actual types/macros come transitively from `phy.h`.
  - Uses kernel-style bit helpers/constants visible in entries: `BIT(...)`, `MASKDWORD`, `RF_PATH_A`, `RF_PATH_B`.
  - No runtime logic, branching, or validation exists here; correctness is entirely in constant data and ordering.
- Integration role:
  - This file is the chip-specific calibration payload consumed elsewhere by the rtw89 RFK engine.
  - Header-exported `*_tbl` objects let driver logic select the right sequence for phase, path, and band without embedding large literal register scripts in control code.
  - The file also serves as a hardware programming manifest: repeated address families (`0x58xx` vs `0x78xx`, `0x12xx` vs `0x32xx`) show mirrored programming for path A/B.
- Risks:
  - Extremely order-sensitive hardware sequences; reordering or deduplicating “similar” writes could silently break calibration.
  - Heavy use of magic addresses/masks/values with no local comments makes audit and modification difficult.
  - Large A/B and band-specific duplication raises copy/paste drift risk; small mismatches may be intentional or accidental and are hard to distinguish.
  - Several tables toggle single bits or write reset/re-enable patterns; missing one step can leave analog/RF state inconsistent.
- Study notes:
  - Read this as categorized firmware-like data, not algorithmic C.
  - Start with the smaller tables (`dack_reload`, `drck`, `iqk_rxk_cfg`, `read_rxsram_*`) to learn macro semantics before the long `tssi_*` blocks.
  - The `tssi_*` family is the densest area: system bring-up, TX power BB control, DCK, slope calibration, alignment defaults, tracking, moving-average offset, enable/disable.
  - Mirrored register regions are a useful map: many path-B tables are path-A tables shifted to a different base, with a few value differences worth reviewing carefully.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_rfk_table.h`

- Purpose: declaration header for the RTW8852C RF calibration tables exported from the companion `.c` file.
- Important symbols/configuration:
  - Includes `phy.h`, which must provide `struct rtw89_rfk_tbl`.
  - Declares one `extern const struct rtw89_rfk_tbl ..._tbl;` per table generated in the `.c` file.
  - Naming mirrors the source exactly, preserving calibration phase/path/band distinctions such as `rtw8852c_tssi_set_aligk_default_defs_6g_b_tbl`.
- Dependencies:
  - Consumers include this header to reference chip-specific RFK tables without seeing the underlying raw arrays.
  - The header depends on consistent macro expansion in the `.c` file: each `RTW89_DECLARE_RFK_TBL(name)` must produce a symbol matching the declared `name##_tbl`.
- Integration role:
  - This is the ABI boundary inside the driver for RFK table lookup. Control logic can stay generic and bind to chip-specific tables through these externs.
  - It centralizes symbol visibility, making the `.c` file a pure definition unit and this header the access surface.
- Risks:
  - Manual extern list must stay synchronized with the `.c` file; missing or stale declarations will break build/link integration.
  - The long flat declaration list is easy to drift when adding new bands/path variants.
  - No grouping comments or ordering constraints are documented, so maintainers must rely on naming consistency.
- Study notes:
  - Use this file as the index for the calibration dataset: it shows the full exported surface area more clearly than the implementation file.
  - The declaration order also reveals the driver’s major RFK domains: DACK/DRCK/IQK/DPK first, then a large TSSI configuration/calibration/control block.
