# Chunk Research: chunk_ad3088c2bbd9_0001

Source path: `sources/linux/drivers/net/wireless/broadcom/b43/radio_2056.c`
Line range: 1-4003

## Scope

This chunk is the opening data-table section of the Broadcom b43 2056 radio support file. It contains local table entry types, upload flag macros, revision-specific radio initialization tables, table aggregation macros, and the beginning of the first channel switch table.

The range is almost entirely static constant data. It does not include the later functions that choose tables by PHY/radio revision, upload init tables to hardware, or search channel table entries by frequency.

## APIs And Data Defined

- `struct b2056_inittab_entry` models one radio init register slot with a 5 GHz value, a 2.4 GHz value, and flags.
- `B2056_INITTAB_ENTRY_OK` marks valid designated entries; absent entries remain zeroed and are skipped later.
- `B2056_INITTAB_UPLOAD` marks entries uploaded by default; `NOUPLOAD` entries are only uploaded when callers request `ignore_uploadflag`.
- `UPLOAD` and `NOUPLOAD` are initializer shorthand macros for the `flags` field.
- `struct b2056_inittabs_pts` groups one SYN, TX, and RX init table plus lengths.
- Init table arrays are defined for `phy_rev3`, `phy_rev4`, `radio_rev5`, `radio_rev6`, `radio_rev7_9`, `radio_rev8`, and sparse `radio_rev11`. Each table family has SYN/TX/RX arrays keyed by `B2056_SYN_*`, `B2056_TX_*`, and `B2056_RX_*` register indexes from `radio_2056.h`.
- `INITTABSPTS(prefix)` creates grouped `struct b2056_inittabs_pts` constants for all seven table families using `ARRAY_SIZE`.
- `RADIOREGS3(...)` maps 37 channel-table radio bytes into fields of `struct b43_nphy_channeltab_entry_rev3`.
- `PHYREGS(...)` maps six PHY bandwidth/SFO fields into the embedded `phy_regs` struct.
- `b43_nphy_channeltab_phy_rev3[]` starts at line 3076. In this chunk it includes entries from 4920 MHz through 2437 MHz; the 2442 MHz entry begins immediately after the chunk.

The visible table values program broad hardware areas: SYN common/top-bias/RCCAL/PLL/logen blocks; TX IQ/LOFT/TSSI/internal PA/PAD/PGA/mixer/baseband/LPF blocks; RX RSSI/LNA/mixer/TIA/LPF/VGA blocks; and channel-specific PLL, logen, RX tune, TX boost, and PHY bandwidth values.

## Control Flow

There is no executable control flow in this chunk. Runtime control flow is implied by later consumers:

1. A later revision selector chooses one `b2056_inittabs_pts` group based on `dev->phy.rev` or `phy->radio_rev`.
2. Upload code iterates each SYN/TX/RX array by index. If `B2056_INITTAB_ENTRY_OK` is absent, the slot is skipped. If `B2056_INITTAB_UPLOAD` is set, or the caller requested `ignore_uploadflag`, the band-specific `.ghz5` or `.ghz2` value is written to `routing | index`.
3. Channel-switch code later selects a `b43_nphy_channeltab_entry_rev3` by frequency and writes the fields initialized by `RADIOREGS3` and `PHYREGS` to radio and PHY registers.

The arrays themselves rely on designated initializers as an address-to-value map. Sparse or missing entries are intentional only if later upload logic treats zero flags as invalid.

## State And Data Effects

This chunk defines immutable static data only. It has no local mutable state and performs no I/O.

The data affects device state when consumed later:

- Init table upload writes the same TX table to TX0 and TX1 and the same RX table to RX0 and RX1, while SYN is written without a TX/RX core routing prefix.
- `.ghz5` and `.ghz2` values are stored separately even though most visible entries are identical across bands.
- `UPLOAD` entries identify the subset normally programmed during radio init. `NOUPLOAD` values preserve defaults unless a caller requests a full upload.
- The channel table drives per-frequency PLL calibration, divider/filter/logen settings, RX LNA tuning, TX boost tuning for both radio cores, and six PHY bandwidth/SFO registers.

## Dependencies

- Direct includes in this chunk are `b43.h`, `radio_2056.h`, and `phy_common.h`.
- Register index macros such as `B2056_SYN_PLL_CP2`, `B2056_TX_PADA_IDAC`, `B2056_RX_LNAA2_IDAC`, routing prefixes such as `B2056_TX0` and `B2056_RX1`, and the public channel table type are defined in `radio_2056.h`.
- `struct b43_nphy_channeltab_entry_rev3` is declared in `radio_2056.h` with 37 radio byte fields plus `struct b43_phy_n_sfo_cfg phy_regs`.
- `ARRAY_SIZE`, `bool`, `u8`, `u16`, and `struct b43_wldev` come through kernel and b43 headers.
- Later in this same file, `b43_nphy_get_inittabs_rev3`, `b2056_upload_inittabs`, `b2056_upload_syn_pll_cp2`, and `b43_nphy_get_chantabent_rev3` consume the tables defined here.
- `phy_n.c` consumes channel table entries in radio 2056 setup paths, writing fields such as `radio_syn_pll_vcocal1`, `radio_rx0_lnaa_tune`, and `radio_tx*_boost_tune` to hardware.

## Risks And Invariants

- Numeric table fidelity is the main invariant. These values are hardware programming data; a wrong byte can silently misconfigure PLL, RX, TX, or PHY state.
- The designated initializer indexes must match `radio_2056.h`. Any renumbering or mismatch would redirect values to the wrong hardware register.
- `RADIOREGS3` argument order is an ABI between this file and `struct b43_nphy_channeltab_entry_rev3`; swapping arguments compiles but changes channel programming.
- `B2056_INITTAB_ENTRY_OK` gates upload. Forgetting `UPLOAD`/`NOUPLOAD` leaves an array slot zero-initialized and skipped, even if `.ghz5`/`.ghz2` would otherwise appear valid.
- Sparse `radio_rev11` tables intentionally define only upload-needed override entries. Consumers must tolerate short sparse arrays and zero-flag gaps.
- The chunk ends mid-channel-table. Local validation cannot prove the `b43_nphy_channeltab_phy_rev3[]` initializer is complete or that all 2.4 GHz channel rows are present.

## Unresolved Cross-Chunk References

- Lines after 4003 continue the `b43_nphy_channeltab_phy_rev3[]` entry for 2437 MHz and then add the remaining 2.4 GHz entries; the table closes after this chunk.
- Channel tables for `phy_rev4`, `radio_rev5`, `radio_rev6`, `radio_rev7_9`, `radio_rev8`, and `radio_rev11` begin after this chunk.
- The functions that select init tables by revision, upload entries with `b43_radio_write`, upload `B2056_SYN_PLL_CP2`, and find channel table entries by frequency are outside this chunk.
- The exact register-address semantics for all `B2056_*` constants are outside this source chunk in `radio_2056.h`.
- Higher-level call ordering, band selection, and radio setup decisions are outside this chunk, mainly in later portions of `radio_2056.c` and in `phy_n.c`.
