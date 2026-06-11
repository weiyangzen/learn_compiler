# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2056.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2056.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2056.c/chunk-fe7d80aedd99-00001-of-00002_research.md` |
| 2 | 262144-520969 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2056.c/chunk-fe7d80aedd99-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-fe7d80aedd99-00001-of-00002`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2056.c`

This chunk is data-heavy radio initialization and channel-table source for the Broadcom `b43` wireless driver’s IEEE 802.11n BCM2056 radio support. It contains static register programming tables for SYN/TX/RX radio blocks across PHY/radio revisions, plus the beginning of a channel table mapping frequencies to radio and PHY register settings.

Important local symbols:
- `struct b2056_inittab_entry`: per-register initialization entry with separate `ghz5` and `ghz2` values plus `flags`.
- `B2056_INITTAB_ENTRY_OK`, `B2056_INITTAB_UPLOAD`, `UPLOAD`, `NOUPLOAD`: encode whether an entry is valid and whether it should be uploaded/written.
- `struct b2056_inittabs_pts`: groups three initialization tables: `syn`, `tx`, and `rx`, each with a length.
- `INITTABSPTS(prefix)`: builds grouped table descriptors using `ARRAY_SIZE`.
- Initialization table groups visible:
  - `b2056_inittab_phy_rev3_{syn,tx,rx}`
  - `b2056_inittab_phy_rev4_{syn,tx,rx}`
  - `b2056_inittab_radio_rev5_{syn,tx,rx}`
  - `b2056_inittab_radio_rev6_{syn,tx,rx}`
  - `b2056_inittab_radio_rev7_9_{syn,tx,rx}`
  - `b2056_inittab_radio_rev8_{syn,tx,rx}`
  - `b2056_inittab_radio_rev11_{syn,tx,rx}`
- `RADIOREGS3(...)`: positional macro mapping 37 channel-table arguments into named `b43_nphy_channeltab_entry_rev3` radio fields.
- `PHYREGS(...)`: positional macro mapping six values into `.phy_regs.phy_bw1a` through `.phy_regs.phy_bw6`.
- `b43_nphy_channeltab_phy_rev3[]`: begins a large static table of channel/frequency-specific register values, covering many 5 GHz frequencies and then 2.4 GHz frequencies before this chunk truncates.

Dependencies visible from includes:
- `b43.h` likely provides core driver types/macros such as `ARRAY_SIZE`.
- `radio_2056.h` provides the `B2056_*` register index constants and channel table struct declarations.
- `phy_common.h` provides shared PHY definitions used by the channel entries.

Integration role:
- The init tables are indexed by symbolic register constants, so table position is the hardware register selector.
- The grouped `b2056_inittabs_pts` descriptors let later code select a revision-specific SYN/TX/RX table set without hard-coding three arrays separately.
- The channel table binds `.freq` to radio PLL/logen/RX/TX tuning registers and PHY bandwidth registers. Runtime channel setup likely searches by frequency and writes the associated fields.
- `ghz5`/`ghz2` values support band-dependent programming, although many visible entries use identical values for both bands.

Risks and maintenance notes:
- This is positional hardware data. Small value changes can silently affect RF behavior, calibration, regulatory operation, or device bring-up.
- `RADIOREGS3` is especially fragile: each call has 37 unnamed positional values, so one shifted argument corrupts all following field assignments.
- Sparse designated array initializers rely on `B2056_*` constants matching the radio register map. Changing constants or enum order would alter table layout.
- `UPLOAD` vs `NOUPLOAD` is behaviorally important; many revision differences are expressed only by toggling upload flags or a few hex constants.
- The chunk ends mid-entry at `PHYR`, so the channel table is incomplete here and no conclusion should be drawn about its full coverage or terminating structure.

Study notes:
- Compare revisions by table family: rev3/rev4 are broad full tables; rev11 visible tables are compact upload-only overrides.
- Useful landmarks are PLL entries in SYN tables, PA/PGA/GMBB entries in TX tables, and LNA/MIX/TIA/RXLPF/VGA entries in RX tables.
- The comment cites `https://bcm-v4.sipsolutions.net/802.11/Radio/2056/ChannelTable` as the source for the visible channel table data.

### Chunk 2: `chunk-fe7d80aedd99-00002-of-00002`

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
