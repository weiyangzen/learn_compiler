## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_n.h`
Purpose: master N-PHY register map and state definitions for Broadcom 802.11n support. Most of the file is symbolic register/bitfield naming so implementation code can program PHY/RF blocks without hardcoded offsets.

Important symbols/configuration: `B43_NPHY_*` covers BB config, gain/clip thresholds, RF control sequencers, IQ/TSSI/TX power control, radar, filter coefficients, and rev-specific aliases like `B43_NPHY_REV3_*` / `B43_NPHY_REV7_*`. Data structures hold persistent calibration/runtime state: `b43_chanspec`, `b43_phy_n_iq_comp`, RSSI/TX/RX cal caches, `b43_phy_n_txpwrindex`, `b43_phy_n_pwr_ctl_info`, and the large `struct b43_phy_n` driver-private N-PHY state.

Dependencies: includes `phy_common.h` and `ppr.h`; uses `enum nl80211_channel_type`, `u8/u16/u32/s8/s16/s32`, `bool`, and forward declarations `struct b43_wldev`, `struct b43_phy_operations`. `struct b43_phy_n` embeds `struct b43_ppr`.

Integration role: shared ABI between N-PHY logic, radio/channel tables, calibration paths, and TX power control. `extern const struct b43_phy_operations b43_phyops_n;` is the handoff point to the rest of the driver.

Risks: many rev-overloaded register aliases share offsets; misuse across PHY revisions can silently program the wrong hardware behavior. The state struct is large and calibration-heavy, so partial initialization or stale cache reuse would be risky.

Study notes: read this as a hardware contract, not logic. Group registers by subsystem (`RFCTL`, gain/clip, `TXPCTL`, IQ cal) and track which fields in `struct b43_phy_n` mirror which register families.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/pio.c`
Purpose: implements PIO-mode frame transmit/receive paths for b43 as an alternative to DMA, including queue setup/teardown, TX scheduling, TX status completion, RX polling, and suspend/resume.

Important symbols/configuration: cookie encoding is central (`generate_cookie`, `parse_cookie`): upper 4 bits identify the PIO queue, lower 12 bits identify the packet slot. Queue MMIO base selection depends on `core_rev` via `index_to_pioqueue_base`, `pio_txqueue_offset`, and `pio_rxqueue_offset`. TX path splits on hardware revision: rev `< 8` uses 16-bit writes, rev `>= 8` uses 32-bit writes (`tx_write_2byte_queue` / `tx_write_4byte_queue` and matching frame functions). Queue accounting uses `buffer_size`, `buffer_used`, `free_packet_slots`, and `stopped`.

Dependencies: includes local driver headers `b43.h`, `pio.h`, `dma.h`, `main.h`, `xmit.h`; calls into shared helpers such as `b43_generate_txhdr`, `b43_block_read/write`, `b43_rx`, `b43_fill_txstatus_report`, `b43_stop_queue`, `b43_wake_queue`, `b43_dma_direct_fifo_rx`, and mac80211 skb/status APIs.

Integration role: this is the operational glue between mac80211 skbs and hardware FIFO MMIO. `b43_pio_init/free` wire the subsystem into device bringup/teardown; `b43_pio_tx`, `b43_pio_handle_txstatus`, and `b43_pio_rx` are the live data path.

Risks: queue buffer sizing for rev `>= 8` uses a hardcoded `1920` with an explicit `FIXME`, so capacity logic may be approximate. Cookie decoding assumes static queue mapping and valid slot lifetime. RX is polling-style with retry loops/timeouts and count guard; malformed headers or MMIO desync can cause drops or long loops.

Study notes: follow one packet end-to-end: `b43_pio_tx` -> `pio_tx_frame` -> status completion in `b43_pio_handle_txstatus`. On RX, the framing contract is “read firmware RX header, validate, pad as expected by upper layers, then hand to `b43_rx`”.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/pio.h`
Purpose: PIO subsystem header defining queue register layouts, queue metadata structs, MMIO accessors, and public PIO entry points.

Important symbols/configuration: separate register definitions exist for queue revisions `<=7` (`B43_PIO_*`) and `>=8` (`B43_PIO8_*`), especially TXCTL/RXCTL layout and data register width. `B43_PIO_MAX_NR_TXPACKETS` fixes the software slot array at 32. `struct b43_pio_txqueue` tracks buffer accounting, stop state, mac80211 priority, per-slot metadata, and cached core revision; `struct b43_pio_rxqueue` is much smaller.

Dependencies: includes `b43.h` plus kernel list/skbuff/io/interrupt types. Inline accessors are thin wrappers over generic device MMIO helpers `b43_read16/32` and `b43_write16/32`.

Integration role: shared contract for `pio.c` and any caller invoking `b43_pio_init`, `b43_pio_tx`, RX/status handling, or suspend/resume. The header also encodes the hardware register ABI used by the implementation.

Risks: the dual 16-bit/32-bit register interface means callers must always branch on queue revision consistently. `buffer_size`/`buffer_used` are `u16`, so assumptions about queue capacity stay narrow.

Study notes: read this before `pio.c`; it explains why the implementation has two nearly parallel fast paths and how packet-slot bookkeeping is structured.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/ppr.c`
Purpose: power-per-rate utility layer for building and modifying per-rate transmit power tables, including SPROM-derived maxima.

Important symbols/configuration: `ppr_for_each_entry` flattens the union-backed table for generic operations. Simple transforms are `b43_ppr_clear`, `b43_ppr_add`, `b43_ppr_apply_max`, `b43_ppr_apply_min`, and `b43_ppr_get_max`. `b43_ppr_load_max_from_sprom` is the substantive routine: it selects SPROM fields by `enum b43_band`, computes base max power from both cores, subtracts per-rate offsets, and fills CCK/OFDM/MCS arrays; N-PHY rev `>= 3` gets extra CDD/STBC reductions.

Dependencies: includes `ppr.h` and `b43.h`; relies on `struct ssb_sprom`, `struct b43_phy`, `enum b43_band`, kernel helpers like `min/max/clamp_val`, and visible PHY type checks against `B43_PHYTYPE_N`.

Integration role: feeds TX power control and calibration code with bounded per-rate limits sourced from board data. The `b43_phy_n` state in `phy_n.h` embeds a `b43_ppr`, so this module likely supports N-PHY power logic directly.

Risks: SPROM bitfield extraction is dense and band-specific; any wrong nibble selection or unit misunderstanding propagates into all power limits. The code only populates visible rate groups here; behavior for other modulation/bandwidth combinations must come from elsewhere.

Study notes: treat all values as qdbm per the header. The function is easiest to understand as “choose band block, derive `maxpwr`, then fill arrays by subtracting 4-bit half-dB-ish offsets times two”.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/ppr.h`
Purpose: compact type definition for power-per-rate tables and declarations for the helper routines in `ppr.c`.

Important symbols/configuration: rate-group sizes are fixed by `B43_PPR_CCK_RATES_NUM`, `B43_PPR_OFDM_RATES_NUM`, `B43_PPR_MCS_RATES_NUM`, with total flattened size `B43_PPR_RATES_NUM`. `struct b43_ppr_rates` names the supported groups: `cck`, `ofdm`, `ofdm_20_cdd`, `mcs_20`, `mcs_20_cdd`, `mcs_20_stbc`, `mcs_20_sdm`. `struct b43_ppr` overlays those groups with `__all_rates[]` for bulk iteration.

Dependencies: only `linux/types.h` plus forward declarations of `struct b43_wldev` and `enum b43_band`.

Integration role: this header is the stable in-driver representation of board/runtime power limits. Other PHY code can either address semantic subarrays or iterate the flat array.

Risks: the union layout is relied on explicitly by `BUILD_BUG_ON` in `b43_ppr_clear`; adding fields or reordering rate groups would silently break generic walkers unless updated everywhere.

Study notes: this is a data-model header. The most important design choice is the union between structured rate groups and contiguous bytes, enabling both readable indexed access and bulk transforms.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2055.c`
Purpose: static data and helpers for Broadcom 2055 radio programming used with N-PHY hardware: default radio init values and revision-2 channel-switch tables.

Important symbols/configuration: `struct b2055_inittab_entry` stores per-register 5 GHz / 2.4 GHz defaults plus flags; `b2055_inittab[]` is the large initializer, with `UPLOAD` vs `NOUPLOAD` controlling whether normal upload writes the register. `b2055_upload_inittab` walks that table, selects band-specific values, writes registers, and flushes every four writes via `b43_read32(B43_MMIO_MACCTL)`. The `RADIOREGS` and `PHYREGS` macros compress initialization of `b43_nphy_channeltab_rev2[]`, which maps channel number to frequency, an unknown `unk2`, radio programming bytes, and PHY SFO config. `b43_nphy_get_chantabent_rev2` is a linear lookup by channel.

Dependencies: includes `b43.h`, `radio_2055.h`, `phy_common.h`; calls `b43_radio_write16` and `b43_read32`. The channel table type comes from the header and embeds `struct b43_phy_n_sfo_cfg`.

Integration role: provides immutable hardware tuning data used during radio bringup and channel changes. It is effectively firmware-like board-independent configuration compiled into the driver.

Risks: the tables are magic-number heavy and hardware-specific; a single bad entry can break only certain channels/bands and be hard to diagnose. Channel lookup is linear, acceptable for small tables but still a manual data-maintenance point. `unk2` is explicitly undocumented here.

Study notes: separate the file mentally into two assets: default radio register init and channel-switch tuning table. The macros hide field names; cross-reference `radio_2055.h` to see what each byte in `RADIOREGS(...)` means.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2055.h`
Purpose: register namespace and type declarations for the 2055 radio plus public APIs for init-table upload and channel-table lookup.

Important symbols/configuration: defines the 2055 radio register addresses (`B2055_*`) with per-core RX/TX/baseband naming. `struct b43_nphy_channeltab_entry_rev2` documents the exact contents of each channel-table row: channel/frequency, unknown field `unk2`, 22 radio-programming bytes, and PHY-side `struct b43_phy_n_sfo_cfg phy_regs`.

Dependencies: includes `linux/types.h` and `tables_nphy.h`; forward references `struct b43_wldev` in function prototypes.

Integration role: consumers use this header to interpret channel-table data and call `b2055_upload_inittab` / `b43_nphy_get_chantabent_rev2`. It is the schema backing the large static tables in `radio_2055.c`.

Risks: this is a low-level ABI header for magic register indices; any mismatch with the data table order or with actual silicon meaning would corrupt programming. The presence of `unk2` shows incomplete semantic documentation.

Study notes: this header is the legend for `radio_2055.c`. Read it alongside the macros there to decode which tuning byte controls PLL, VCO, LGBUF, RX RF, or TX trim state.
