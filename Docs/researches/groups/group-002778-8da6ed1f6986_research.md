## `sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2056.h`
- Purpose: register map and channel-table ABI for Broadcom 2056 N-PHY radio support. This header is mostly hardware address constants plus the `b43_nphy_channeltab_entry_rev3` layout used during channel switches.
- Important symbols: bank selectors `B2056_SYN/TX0/TX1/RX0/RX1/ALLTX/ALLRX`; hundreds of per-block register offsets for SYN, TX, and RX paths; power/control bit masks like `B2056_LNA1_A_PU`, `B2056_MIXA_PU_GM`, `B2056_VCM_MASK`; exported APIs `b2056_upload_inittabs`, `b2056_upload_syn_pll_cp2`, `b43_nphy_get_chantabent_rev3`.
- Dependencies: `linux/types.h` for `u8/u16`; `tables_nphy.h` for `struct b43_phy_n_sfo_cfg`; forward use of `struct b43_wldev` from implementation units.
- Integration role: this is the shared contract between radio programming code and channel-switch logic. The `b43_nphy_channeltab_entry_rev3` packs both radio writes and PHY-side bandwidth/SFO values for a single frequency entry.
- Risks: the file visibly contains a full duplicate copy of most macro definitions, which is easy to desynchronize and suggests source-generation or merge hygiene issues. Many names are reserved-address placeholders, so misusing them in code is hard to review semantically.
- Study notes: read this as a hardware namespace map, not logic. The useful structure is the grouping: synthesizer setup first, then per-core TX/RX tune fields, then the rev3 channel-table struct that names which registers actually vary per frequency.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2057.c`
- Purpose: static init tables and channel-frequency lookup tables for radio 2057 across several PHY/radio revision pairings, plus helpers to upload init values and resolve a channel-table entry.
- Important symbols/configuration: revision-specific init arrays `r2057_rev4_init`, `r2057_rev5_init`, `r2057_rev5a_init`, `r2057_rev7_init`, `r2057_rev9_init`, `r2057_rev14_init`; helper macros `RADIOREGS7`, `RADIOREGS7_2G`, `PHYREGS` build struct initializers; channel tables are split by compatible PHY/radio combinations.
- Dependencies: `b43.h` for device/PHY types, `b43_radio_write`, `B43_WARN_ON`, `ARRAY_SIZE`; `radio_2057.h` for struct definitions; `phy_common.h` for shared PHY interfaces.
- Integration role: `r2057_upload_inittabs()` chooses a revision table from `phy->rev` and `phy->radio_rev` and programs raw radio registers. `r2057_get_chantabent_rev7()` maps a requested frequency to the correct struct type (`rev7` full 2G/5G or `rev7_2g`) so higher-level channel-switch code can emit register writes and PHY config.
- Risks: supported combinations are sparse and silent gaps exist; unsupported pairings leave `table` unset until `B43_WARN_ON(!table)`. Some tables are annotated as extracted from vendor MMIO dumps, with one rev8 table commented out as uncertain, so provenance is partly empirical rather than derived from public spec.
- Study notes: the channel tables encode device tuning policy. 2.4 GHz entries mainly vary PLL/MMD values and a few gain/tune bytes gradually across channels; 5 GHz entries change a broader set of TX/RX path tuning fields. The split between `rev7` and `rev7_2g` mirrors hardware/firmware families that either support full dual-band per-entry tuning or 2.4 GHz-only subsets.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2057.h`
- Purpose: register definitions and channel-table data structures for the 2057 radio family.
- Important symbols: a dense register map from global analog/RFPLL blocks through per-core TX/RX blocks; `R2057v7_*` defines extend the register space for later revisions; `R2057_VCM_MASK` is a small shared field mask; structs `b43_nphy_chantabent_rev7` and `b43_nphy_chantabent_rev7_2g` define the per-frequency programming payloads.
- Dependencies: `linux/types.h`; `tables_nphy.h` for `struct b43_phy_n_sfo_cfg`; implementation-side dependency on `struct b43_wldev`.
- Integration role: this header provides the symbolic register numbering that `radio_2057.c` tables conceptually target, and it defines the ABI that channel-switch code consumes after lookup.
- Risks: register names are highly hardware-specific and mostly untyped byte fields, so there is little compile-time protection against mixing 2G/5G or core0/core1 registers. The `*_NU` suffixes imply “not used” or uncertain semantics, but they remain part of the exposed map.
- Study notes: unlike 2056, the register space is flatter: one numeric address space with per-core regions. The two channel-table structs differ only by whether 5 GHz-specific tuning bytes are present, which is a good cue for how callers must branch.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2059.c`
- Purpose: init data and per-channel lookup table for the 2059 HT-PHY radio, plus upload/lookup helpers.
- Important symbols/configuration: `r2059_phy_rev1_init` is the only init table present; `RADIOREGS` and `PHYREGS` macros pack register/PHY values into `struct b43_phy_ht_channeltab_e_radio2059`; `b43_phy_ht_channeltab_radio2059` spans 2.4 GHz and 5 GHz channels.
- Dependencies: `b43.h` and `radio_2059.h`; `b43_radio_write`, `B43_WARN_ON`, `ARRAY_SIZE`; the struct embeds `struct b43_phy_ht_channeltab_e_phy` from `phy_ht.h` via the header.
- Integration role: `r2059_upload_inittabs()` applies early radio setup for PHY rev 1 and writes to all cores via `R2059_ALL | table[0]`. `b43_phy_ht_get_channeltab_e_r2059()` is the frequency-to-entry selector used by HT channel-switch code.
- Risks: only PHY rev 1 is supported in this file. The large channel table includes an explicit TODO that channels 12 and 13 are from an old 5.x driver and outdated versus the newer MMIO dump provenance, so those entries are lower-confidence.
- Study notes: compared with 2057, the table schema is smaller and more HT-specific. The all-core write in init suggests the register addressing model includes a core-select prefix rather than separate duplicated register names.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2059.h`
- Purpose: minimal public interface for 2059 radio handling: core-select constants, a few key register IDs, the per-channel table struct, and function prototypes.
- Important symbols: core selectors `R2059_C1/C2/C3/ALL`; a subset of calibration-related registers like `R2059_RCAL_CONFIG`, `R2059_RFPLL_MASTER`, `R2059_RCCAL_*`; `struct b43_phy_ht_channeltab_e_radio2059` stores one frequency’s radio and PHY programming values.
- Dependencies: `linux/types.h`; `phy_ht.h` for `struct b43_phy_ht_channeltab_e_phy`.
- Integration role: this header is the type bridge between generic HT PHY code and the 2059-specific table source in `radio_2059.c`.
- Risks: only a narrow subset of the 2059 register map is exposed here, so callers needing more symbols must reach elsewhere or hardcode values. That keeps the interface small but means the source file carries much of the practical knowledge.
- Study notes: the struct field names (`radio_syn16`, `radio_rxtx4a`, etc.) are symbolic by address rather than descriptive function, which hints the data was derived from dumps more than from a detailed public hardware spec.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/rfkill.c`
- Purpose: hardware RF-kill polling and state synchronization between device MMIO, driver state, and mac80211/wiphy rfkill state.
- Important symbols/configuration: `b43_is_hw_radio_enabled()` reads `B43_MMIO_RADIO_HWENABLED_HI` and inverts `B43_MMIO_RADIO_HWENABLED_HI_MASK`; `b43_rfkill_poll()` is the poll callback for the hardware radio button.
- Dependencies: `b43.h` for device types, status helpers, MMIO read, power management (`b43_bus_powerup`, `b43_bus_may_powerdown`), device enable/disable, status constants, logging, and software rfkill control; cfg80211 API `wiphy_rfkill_set_hw_state`.
- Integration role: if the device is not initialized enough to read the RF state, the callback temporarily powers it up, reads the hardware bit, updates `dev->radio_hw_enable`, informs the wiphy, and keeps software state (`dev->phy.radio_on`) aligned via `b43_software_rfkill()`.
- Risks: this path runs under `wl->mutex` and conditionally powers hardware up/down in a polling context, so ordering matters. The code assumes `wl->current_dev` is valid. Hardware/software rfkill divergence is handled, but only after state-change detection.
- Study notes: the hardware bit is inverted: masked means disabled. Also note the distinction between “hardware button state” and “software radio state”; the function reconciles them but tracks them separately.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/rfkill.h`
- Purpose: small declaration header for the rfkill support entry points.
- Important symbols: `b43_rfkill_poll()` and `b43_is_hw_radio_enabled()`.
- Dependencies: only forward declarations for `struct ieee80211_hw` and `struct b43_wldev`.
- Integration role: keeps rfkill consumers decoupled from implementation details and avoids pulling `b43.h` everywhere.
- Risks: none in the header itself; semantics depend entirely on `rfkill.c`.
- Study notes: the narrow interface suggests the rest of the driver treats rfkill as a side feature rather than a large subsystem.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/sdio.c`
- Purpose: SDIO transport glue that wraps an SDIO function as an SSB bus host for the b43 driver, including quirk lookup and IRQ dispatch.
- Important symbols/configuration: `B43_SDIO_BLOCK_SIZE` is fixed at 64 bytes; `b43_sdio_quirks[]` maps vendor/device IDs to SSB bus quirks such as `SSB_QUIRK_SDIO_READ_AFTER_WRITE32`; supported SDIO IDs are Broadcom Nintendo Wii and a CGUYS device.
- Dependencies: Linux MMC/SDIO core, `linux/ssb/ssb.h`, `sdio.h`, `b43.h`; functions include `sdio_set_block_size`, `sdio_enable_func`, `sdio_claim_irq`, `ssb_bus_sdiobus_register`, `ssb_bus_unregister`.
- Integration role: `b43_sdio_probe()` parses SDIO CIS tuples to find a chip ID tuple (`HNBU_CHIPID`), configures the function, allocates `struct b43_sdio`, and registers an SSB bus. `b43_sdio_request_irq()`/`free_irq()` provide the IRQ hookup used by the main device driver. The dispatcher drops the SDIO host lock around the actual b43 IRQ handler.
- Risks: tuple parsing assumes the vendor/device info is present in tuple code `0x80` with size 5; absent or malformed tuples abort probing. IRQ dispatch dereferences `sdio->irq_handler_opaque` and `irq_handler` after only status gating, so correct lifetime setup/teardown is critical. Error paths are careful but intertwined with host claim/release ordering.
- Study notes: this file is bridge code, not radio logic. The key design is layering SDIO beneath SSB, because b43 internally expects an SSB-backed core. Releasing the host before invoking the device IRQ handler avoids lock inversion with handler code that may perform SDIO operations.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/sdio.h`
- Purpose: conditional SDIO interface for b43, with real declarations under `CONFIG_B43_SDIO` and stubs otherwise.
- Important symbols: `struct b43_sdio` holds the embedded `struct ssb_bus` and IRQ callback state; public functions are `b43_sdio_request_irq`, `b43_sdio_free_irq`, `b43_sdio_init`, `b43_sdio_exit`.
- Dependencies: `linux/ssb/ssb.h`; the stub branch assumes `-ENODEV` is available through included kernel headers in translation units.
- Integration role: lets common b43 code call SDIO hooks unconditionally while build configuration decides whether they are functional or compile to no-ops.
- Risks: the non-SDIO inline stubs silently degrade behavior to “not supported,” so callers must handle `-ENODEV` correctly. The header itself does not include `<linux/errno.h>`, relying on transitive includes.
- Study notes: this is a standard kernel optional-backend pattern. The embedded SSB bus object explains why probe/remove in `sdio.c` revolve around SSB registration rather than directly creating a b43 device.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/sysfs.c`
- Purpose: exposes a writable sysfs knob for interference mitigation mode on G-PHY devices.
- Important symbols/configuration: `get_integer()` parses up to 10 decimal characters with `simple_strtol`; `DEVICE_ATTR(interference, 0644, ...)` defines the sysfs file; accepted user values map `0..3` to `B43_INTERFMODE_*`.
- Dependencies: Linux capability checks (`CAP_NET_ADMIN`), sysfs helpers (`sysfs_emit`, `device_create_file`), `b43.h`, `main.h`, `phy_common.h`; uses `wldev->phy.ops->interf_mitigation`.
- Integration role: `b43_sysfs_register()` installs the attribute once the device is initialized; show/store lock `wl->mutex`, verify permissions, gate on PHY type or callback presence, and hand actual mitigation changes to the PHY ops implementation.
- Risks: show path only supports `B43_PHYTYPE_G`; store path does not enforce G-PHY explicitly and instead relies on the ops callback. `simple_strtol` is legacy parsing and accepts prefixes/partial content more loosely than stricter helpers. The hardcoded text/number ABI is user-visible and must remain stable once exposed.
- Study notes: this is a thin policy surface over PHY ops. The mode numbers are the real interface; the descriptive strings are just for humans. `B43_INTERFMODE_AUTOWLAN` is accepted on write but not rendered explicitly on read, which is a small asymmetry to remember.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/sysfs.h`
- Purpose: declaration header for sysfs registration lifecycle.
- Important symbols: `b43_sysfs_register()` and `b43_sysfs_unregister()`.
- Dependencies: only a forward declaration of `struct b43_wldev`.
- Integration role: lets core bring-up/teardown code add or remove the interference sysfs attribute without depending on implementation details.
- Risks: none in the header.
- Study notes: the interface is intentionally tiny because only one attribute is implemented here.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/tables.c`
- Purpose: defines static PHY lookup tables used by legacy/G-PHY algorithms and provides accessors for OFDM/G tables in hardware memory.
- Important symbols/configuration: exported constant arrays like `b43_tab_rotor`, `b43_tab_retard`, `b43_tab_finefreqa/g`, noise tables, sigma-square tables, and RSSI AGC tables; `assert_sizes()` uses `BUILD_BUG_ON` to pin array lengths to the constants in `tables.h`.
- Dependencies: `b43.h`, `tables.h`, `phy_g.h`; MMIO/PHY helpers `b43_phy_read/write`; `struct b43_phy_g` fields `ofdmtab_addr` and `ofdmtab_addr_direction`.
- Integration role: the arrays are calibration/data assets consumed elsewhere in the PHY code. The read/write helpers implement cached addressing for the OFDM table interface: they only rewrite `B43_PHY_OTABLECTL` when direction or sequential address state changes. `b43_gtab_read/write()` are simpler direct helpers for G-tables.
- Risks: the `assert_sizes()` call in `b43_ofdmtab_read16()` is after `return`, so compile-time assertions depend on the compiler still parsing the dead code. Kernel `BUILD_BUG_ON` usually does, but this is stylistically brittle. The cached-address optimization assumes no concurrent external mutation of `gphy->ofdmtab_addr*`.
- Study notes: the constant tables are data, not algorithms. The more interesting logic is the address-direction cache, which reduces PHY register traffic when reading/writing sequential table entries.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/tables.h`
- Purpose: public declarations for the static table assets and their expected sizes.
- Important symbols: `B43_TAB_*_SIZE` constants and `extern` declarations for all arrays defined in `tables.c`.
- Dependencies: none beyond basic type visibility from includers.
- Integration role: provides compile-time table size contracts that `tables.c` verifies and consumers can rely on for iteration bounds.
- Risks: the header exposes raw arrays without stronger typing or grouping, so callers must know which table matches which PHY path.
- Study notes: this file is purely declarative; the important part is that size macros are part of the ABI between data tables and their consumers.
