# Chunk Research: chunk_1d1a46be5365_0002

Source: `sources/linux/drivers/net/wireless/broadcom/b43/radio_2056.c`
Line range: 4004-10305

## Scope

This chunk starts in the final 2.4 GHz entries of `b43_nphy_channeltab_phy_rev3[]`, then contains the complete rev4/radio-rev5/radio-rev6/radio-rev7_9/radio-rev8/radio-rev11 channel tables and the runtime helpers that select and upload 2056 radio data. The channel table definitions are generated through local `RADIOREGS3(...)` and `PHYREGS(...)` macros defined earlier in the same file.

## APIs

- `b2056_upload_inittabs(struct b43_wldev *dev, bool ghz5, bool ignore_uploadflag)` uploads the selected 2056 radio init tables for SYN, TX0, TX1, RX0, and RX1.
- `b2056_upload_syn_pll_cp2(struct b43_wldev *dev, bool ghz5)` writes only the selected init table's `B2056_SYN_PLL_CP2` value.
- `b43_nphy_get_chantabent_rev3(struct b43_wldev *dev, u16 freq)` returns a pointer to the matching `struct b43_nphy_channeltab_entry_rev3` for N-PHY rev 3-6 style 2056 channel setup, or `NULL` when the radio/PHY revision or frequency is unsupported.
- Internal-only `b43_nphy_get_inittabs_rev3(struct b43_wldev *dev)` maps `dev->phy.rev`/`dev->phy.radio_rev` to one of the earlier `struct b2056_inittabs_pts` bundles.
- Internal-only `b2056_upload_inittab(...)` iterates one init table and calls `b43_radio_write(dev, routing | i, value)` for entries that are valid and either flagged for upload or forced by `ignore_uploadflag`.

## Data Tables

- `b43_nphy_channeltab_phy_rev3[]`: chunk includes only the tail entries for 2442, 2447, 2452, 2457, 2462, 2467, 2472, and 2484 MHz; earlier entries are outside this chunk.
- `b43_nphy_channeltab_phy_rev4[]`: complete 124-entry table, from 4920 MHz through 5910 MHz and then 2.4 GHz channels 2412-2484 MHz.
- `b43_nphy_channeltab_radio_rev5[]`: complete 124-entry table for default PHY revisions with `radio_rev == 5`.
- `b43_nphy_channeltab_radio_rev6[]`: complete 124-entry table for default PHY revisions with `radio_rev == 6`.
- `b43_nphy_channeltab_radio_rev7_9[]`: complete 124-entry table shared by `radio_rev == 7` and `radio_rev == 9`.
- `b43_nphy_channeltab_radio_rev8[]`: complete 124-entry table for `radio_rev == 8`.
- `b43_nphy_channeltab_radio_rev11[]`: complete 124-entry table for `radio_rev == 11`.

Each table entry stores `.freq`, 37 radio-register byte values, and six PHY bandwidth/SFO values under `.phy_regs`. The public struct is declared in `radio_2056.h`; users such as `phy_n.c` write these fields during 2056 channel setup.

## Control Flow

`b43_nphy_get_inittabs_rev3()` first switches on `dev->phy.rev`. PHY rev 3 and 4 use PHY-specific init bundles. All other revisions fall through to `phy->radio_rev`, supporting radio revs 5, 6, 7/9, 8, and 11. Unsupported combinations return `NULL`.

`b2056_upload_inittabs()` calls that selector, warns and returns on `NULL`, then uploads the selected SYN table once and the TX/RX tables twice, routed to TX0/TX1 and RX0/RX1 respectively. The route constants are high address bits from `radio_2056.h`.

`b2056_upload_inittab()` is a straight linear loop over `length`. It skips entries without `B2056_INITTAB_ENTRY_OK`; for valid entries it writes only when `B2056_INITTAB_UPLOAD` is set unless `ignore_uploadflag` overrides that policy. The band flag chooses either `e->ghz5` or `e->ghz2`.

`b2056_upload_syn_pll_cp2()` repeats the init-table selection and writes exactly one SYN register, indexed by `B2056_SYN_PLL_CP2`.

`b43_nphy_get_chantabent_rev3()` selects a channel table using the same revision policy as the init-table selector: PHY rev 3 and 4 get PHY-specific tables; otherwise radio rev 5, 6, 7/9, 8, or 11 selects radio-specific tables. It then performs a linear search over `ARRAY_SIZE(selected_table)` and returns the first entry whose `.freq` equals the requested MHz frequency.

## State And Side Effects

- The channel tables are `static const`; this chunk does not mutate them.
- `b2056_upload_inittab()`, `b2056_upload_inittabs()`, and `b2056_upload_syn_pll_cp2()` have hardware side effects through `b43_radio_write()`.
- `b43_nphy_get_chantabent_rev3()` has no hardware side effect and returns a pointer into static storage.
- Unsupported revision paths use `B43_WARN_ON(1)` in upload helpers and in the channel-table selector's unsupported-radio default case.

## Dependencies

- Depends on earlier local definitions of `struct b2056_inittab_entry`, `struct b2056_inittabs_pts`, `B2056_INITTAB_ENTRY_OK`, `B2056_INITTAB_UPLOAD`, `INITTABSPTS`, `RADIOREGS3`, `PHYREGS`, and the init table bundles named `b2056_inittab_*`.
- Depends on `radio_2056.h` for `B2056_SYN`, `B2056_TX0`, `B2056_TX1`, `B2056_RX0`, `B2056_RX1`, `B2056_SYN_PLL_CP2`, `struct b43_nphy_channeltab_entry_rev3`, and exported prototypes.
- Depends on common driver types and helpers from included headers: `struct b43_wldev`, `struct b43_phy`, `ARRAY_SIZE`, `B43_WARN_ON`, and `b43_radio_write`.
- Visible callers in this tree include N-PHY setup code in `phy_n.c`: channel setup calls `b43_nphy_get_chantabent_rev3()` for PHY revs 3-6, radio setup uploads the returned channel entry fields, and setup also calls `b2056_upload_syn_pll_cp2()`.

## Risks

- The large literal channel tables are fragile: each `RADIOREGS3` call must preserve the exact 37-argument ordering expected by the macro and struct layout. A shifted or missing value would silently configure the wrong register field.
- `b2056_upload_syn_pll_cp2()` indexes `pts->syn[B2056_SYN_PLL_CP2]` without checking `syn_length`; correctness depends on every selected SYN init table being large enough and aligned to the header register constants.
- `b2056_upload_inittab()` constructs addresses as `routing | i`; this assumes table indices are low register offsets and that routing constants do not overlap with those offsets.
- Revision routing is duplicated between `b43_nphy_get_inittabs_rev3()` and `b43_nphy_get_chantabent_rev3()`. A future radio revision must update both paths consistently.
- Channel lookup is linear over 124 entries. That is likely acceptable for channel changes, but there is no validation for duplicate frequencies; first match wins.
- `b43_nphy_get_chantabent_rev3()` warns only for unsupported radio revisions in the default PHY-revision path. A supported revision with an unsupported frequency returns `NULL` silently and relies on caller error handling.

## Unresolved Cross-Chunk References

- The full `b43_nphy_channeltab_phy_rev3[]` table starts before this range, so this chunk cannot independently validate all rev3 entries or the table's beginning.
- Init table contents and `INITTABSPTS(...)` bundle construction are defined earlier; this chunk only consumes those bundles.
- The semantics of each radio field value come from hardware documentation and caller code outside this chunk. This chunk can identify field routing but not prove the literal calibration values are correct.
- Caller-side behavior after `NULL` from `b43_nphy_get_chantabent_rev3()` is outside the chunk except for visible references found in `phy_n.c`.
