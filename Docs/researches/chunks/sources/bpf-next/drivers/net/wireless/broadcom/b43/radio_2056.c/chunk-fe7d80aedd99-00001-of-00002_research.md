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
