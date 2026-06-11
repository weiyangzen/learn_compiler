## `sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2056.c`

This chunk is mostly static RF calibration/channel data plus lookup/upload helpers for Broadcom b43 N-PHY radio 2056 revisions. The data maps supported frequencies to radio/PHY register presets for PHY rev 4 and radio revs 5, 6, 7/9, 8, and 11, with visible continuation from PHY rev 3 data.

Important symbols:
- `b43_nphy_channeltab_phy_rev4`
- `b43_nphy_channeltab_radio_rev5`
- `b43_nphy_channeltab_radio_rev6`
- `b43_nphy_channeltab_radio_rev7_9`
- `b43_nphy_channeltab_radio_rev8`
- `b43_nphy_channeltab_radio_rev11`
- `b43_nphy_get_inittabs_rev3()`
- `b2056_upload_inittab()`
- `b2056_upload_inittabs()`
- `b2056_upload_syn_pll_cp2()`
- `b43_nphy_get_chantabent_rev3()`

The channel tables are arrays of `struct b43_nphy_channeltab_entry_rev3`. Each entry has `.freq` plus `RADIOREGS3(...)` and `PHYREGS(...)` macro payloads. Frequencies include 2.4 GHz channels such as `2412` through `2484`, and many 5 GHz values from `4920` through `5910`, often at 10 MHz or 5 MHz spacing depending on range. The `RADIOREGS3` values differ heavily by radio revision, while `PHYREGS` values follow repeated progression patterns across revisions.

Dependencies visible in this chunk include `struct b43_wldev`, `struct b43_phy`, `struct b2056_inittabs_pts`, `struct b2056_inittab_entry`, `ARRAY_SIZE`, `B43_WARN_ON`, `B2056_*` register/routing constants, flags `B2056_INITTAB_ENTRY_OK` and `B2056_INITTAB_UPLOAD`, and the hardware I/O primitive `b43_radio_write()`.

Integration role:
- `b43_nphy_get_inittabs_rev3()` selects init tables by `dev->phy.rev` first, then by `phy->radio_rev`.
- `b2056_upload_inittabs()` uploads SYN, TX0, TX1, RX0, and RX1 init tables through route prefixes.
- `b2056_upload_syn_pll_cp2()` writes only the `B2056_SYN_PLL_CP2` SYN entry, choosing the 2 GHz or 5 GHz value.
- `b43_nphy_get_chantabent_rev3()` selects the correct channel table for the active PHY/radio revision and linearly searches by exact `freq`.

Risks:
- The tables are hand-maintained numeric register data; one wrong literal can silently misconfigure radio hardware.
- Unsupported `phy->radio_rev` or missing frequency returns `NULL`; callers must handle this.
- Exact-frequency lookup means no nearest-channel fallback is present here.
- `b2056_upload_syn_pll_cp2()` indexes `pts->syn[B2056_SYN_PLL_CP2]`; correctness depends on the SYN table length and index layout defined elsewhere.
- `b2056_upload_inittab()` writes `routing | i`, so routing constants and table ordering are ABI-like hardware contracts.

Study notes:
- Compare table families by revision rather than by individual value first; the same frequency often has identical `PHYREGS` but revision-specific `RADIOREGS3`.
- The 2.4 GHz tables appear after the 5 GHz ranges in each revision-specific array.
- `ignore_uploadflag` forces upload of all entries marked `B2056_INITTAB_ENTRY_OK`, while normal operation uploads only entries with `B2056_INITTAB_UPLOAD`.
- Revision selection distinguishes PHY revisions 3/4 from later PHYs, where radio revision drives both init table and channel table choice.
