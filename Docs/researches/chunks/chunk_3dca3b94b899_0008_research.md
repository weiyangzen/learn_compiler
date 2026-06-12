# Chunk Research: chunk_3dca3b94b899_0008

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`
Line range: 57143-57159

## Scope

This chunk is the closing portion of the exported `const struct rtw89_rfe_parms rtw89_8852c_dflt_parms` initializer. It binds RTW8852C default RFE transmit-power limit tables for 2.4 GHz, 5 GHz, and 6 GHz operation, plus TX-shape limit tables, into the common `rtw89_rfe_parms` structure.

## APIs And Data Exposed

- Initializes `.rule_2ghz.lmt` with `&rtw89_8852c_txpwr_lmt_2g` and `.rule_2ghz.lmt_ru` with `&rtw89_8852c_txpwr_lmt_ru_2g`.
- Initializes `.rule_5ghz.lmt` with `&rtw89_8852c_txpwr_lmt_5g` and `.rule_5ghz.lmt_ru` with `&rtw89_8852c_txpwr_lmt_ru_5g`.
- Initializes `.rule_6ghz.lmt` with `&rtw89_8852c_txpwr_lmt_6g` and `.rule_6ghz.lmt_ru` with `&rtw89_8852c_txpwr_lmt_ru_6g`.
- Initializes `.tx_shape.lmt` with `&rtw89_8852c_tx_shape_lmt` and `.tx_shape.lmt_ru` with `&rtw89_8852c_tx_shape_lmt_ru`.
- Completes the definition of `rtw89_8852c_dflt_parms`, which is declared in `rtw8852c_table.h` and selected by the RTW8852C chip-info table through `.dflt_parms = &rtw89_8852c_dflt_parms`.

The assigned pointer types are defined by `struct rtw89_txpwr_rule_2ghz`, `struct rtw89_txpwr_rule_5ghz`, `struct rtw89_txpwr_rule_6ghz`, and `struct rtw89_tx_shape` in `core.h`. Those types encode the multidimensional table dimensions expected by the common PHY/regulatory code.

## Control Flow

There is no executable control flow inside this chunk. Runtime behavior is indirect:

- During RTW8852C device setup, the chip-info entry points `rtwdev->rfe_parms` at this default parameter object unless firmware/RFE-specific configuration replaces fields elsewhere.
- `rtw89_phy_read_txpwr_limit()` dereferences the `.rule_*ghz.lmt` pointers according to band, bandwidth, transmit chain count, rate section, beamforming state, regulatory domain, 6 GHz power mode, and channel index.
- `rtw89_phy_read_txpwr_limit_ru()` dereferences the `.rule_*ghz.lmt_ru` pointers for OFDMA RU power limits.
- `rtw8852c_set_tx_shape()` reads `rfe_parms->tx_shape.lmt` by band, rate-section shape selector, and regulatory domain to choose TX shaping/band-edge configuration.

## State And Invariants

- The chunk contributes immutable global state: `rtw89_8852c_dflt_parms` is `const`, and all referenced tables are static calibration/regulatory data for this chipset.
- Each non-NULL pointer is required for normal default RTW8852C operation. The common PHY readers do not perform NULL checks before dereferencing these fields.
- The table symbol dimensions must exactly match the pointer types in `core.h`; otherwise this file would fail compilation or, if dimensions were mismatched through an incorrect declaration, consumers would index the wrong memory layout.
- The default object does not initialize `rule_da_*` or `has_da` in this chunk, so direct-antenna-gain override data is absent unless another configuration path supplies it.

## Dependencies

- Earlier in this same source file, the referenced tables are defined:
  - `rtw89_8852c_tx_shape_lmt`
  - `rtw89_8852c_tx_shape_lmt_ru`
  - `rtw89_8852c_txpwr_lmt_2g`
  - `rtw89_8852c_txpwr_lmt_5g`
  - `rtw89_8852c_txpwr_lmt_6g`
  - `rtw89_8852c_txpwr_lmt_ru_2g`
  - `rtw89_8852c_txpwr_lmt_ru_5g`
  - `rtw89_8852c_txpwr_lmt_ru_6g`
- `core.h` provides the `rtw89_rfe_parms` layout and nested pointer types.
- `phy.c` contains the generic transmit-power limit and RU-limit consumers.
- `rtw8852c.c` consumes the default parameter object through RTW8852C chip-info initialization and uses the TX-shape pointer in chip-specific baseband setup.

## Risks

- Any swapped 2 GHz/5 GHz/6 GHz pointer or RU/non-RU pointer would compile only if types line up, but would produce incorrect regulatory power limits at runtime.
- Missing or zero-filled entries in the referenced limit tables are resolved by fallback logic in the PHY readers for some regulatory domains, but that fallback is outside this chunk and depends on the table contents.
- Because consumers dereference through `rtwdev->rfe_parms` without local NULL checks for these fields, partial initialization of this object would be a hard runtime fault.
- The TX-shape RU pointer is initialized here, but visible RTW8852C TX-shape code in nearby consumers reads only `.tx_shape.lmt`; use of `.lmt_ru` may be firmware-driven or handled outside the inspected slice.

## Unresolved Cross-Chunk References

- The full beginning of `rtw89_8852c_dflt_parms` is outside this line range; this chunk only shows the power-limit/TX-shape tail and final closing brace.
- Correctness of the referenced table contents and regulatory fallback values depends on earlier chunks covering the large static table definitions.
- Firmware-loaded RFE parameter override paths in `fw.c` can replace the default pointers in a runtime `rtw89_rfe_parms` instance; that behavior is outside this chunk.
