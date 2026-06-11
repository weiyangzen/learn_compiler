## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy_shim.c`
- Purpose: implements the PHY shim object that lets PHY code call back into driver/MAC services without direct access to `brcms_hardware` / `brcms_c_info` / OS-private state.
- Key symbols: `struct phy_shim_info` stores `wlc_hw`, `wlc`, `wl`; `wlc_phy_shim_attach/detach` allocate and free it; all `wlapi_*` functions are thin wrappers over `brcms_*` timer, interrupt, SHM, MAC/PHY clock, ucode wake override, template RAM, and object-memory helpers.
- Dependencies/integration: depends on `main.h`, `mac80211_if.h`, `phy_shim.h`, and the `brcms_*` control surface; this is effectively an ABI boundary between PHY code and higher driver layers.
- Risks/study notes: almost no policy lives here, so correctness depends on caller sequencing; `wlapi_ucode_sample_init()` is intentionally empty; wrappers assume `physhim` and embedded pointers remain valid for the lifetime of PHY use.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy_shim.h`
- Purpose: declares the PHY shim API and collects PHY-facing constants for radar classification, antenna selection/diversity, preamble type, and TX-power table indexing.
- Key symbols: `RADAR_TYPE_*`, `FRA_*` timing constants, `ANTSEL_*`, `ANT_RX_DIV_*`, `WL_TX_POWER_*` index layout, `BRCMS_N_PREAMBLE_*`, plus all `wlapi_*` prototypes.
- Dependencies/integration: includes only `types.h`; this header is meant for PHY-side inclusion, so it doubles as a small shared contract between PHY code and shim implementation.
- Risks/study notes: there is a declared `wlapi_high_update_phy_mode()` with no implementation visible here; many constants are positional indices into power/rate tables, so mismatches with firmware/PHY expectations would be subtle and high impact.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/pmu.c`
- Purpose: provides small PMU helpers for power-up timing and ALP clock measurement.
- Key symbols: `si_pmu_fast_pwrup_delay()` returns chip-specific transition delays, overriding `PMU_MAX_TRANSITION_DLY` for BCM43224/43225/4313; `si_pmu_measure_alpclk()` measures ALP using `pmu_xtalfreq` when PMU rev >= 10 and external LPO is available.
- Dependencies/integration: uses BCMA core MMIO (`bcma_read32/write32`), chip ID/PMU revision helpers from `aiutils.h`, and register layout/macros from `chipcommon.h`, `brcm_hw_ids.h`, and `soc.h`.
- Risks/study notes: ALP measurement depends on external LPO availability and a timed latch/udelay sequence; the function returns `0` for unsupported PMU revisions or unavailable LPO, so callers must treat `0` as “unknown/unsupported,” not necessarily “0 KHz.”

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/pmu.h`
- Purpose: public header for the two PMU helpers.
- Key symbols: `si_pmu_fast_pwrup_delay()` and `si_pmu_measure_alpclk()`.
- Dependencies/integration: includes `types.h` for forward declarations and basic types; meant to be consumed by brcmsmac core code needing PMU timing/frequency data.
- Risks/study notes: the interface is intentionally tiny; semantics such as `0` meaning “cannot measure” are only evident from the `.c` implementation.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/pub.h`
- Purpose: central public driver header for shared constants, public state, rate-set structs, BSS description, feature flags, and common core function prototypes.
- Key symbols: PHY type constants (`PHY_TYPE_*`), bandwidth constants, RSSI thresholds, antenna/chain defaults, `struct brcm_rateset`, `struct brcms_c_rateset`, `struct brcms_bss_info`, and `struct brcms_pub` holding driver-wide externally visible state.
- Dependencies/integration: pulls in BCMA, `brcmu_wifi.h`, `types.h`, and `defs.h`; many other brcmsmac units depend on this header for type definitions and exported `brcms_c_*` entry points.
- Risks/study notes: this is a high-fanout contract header, so layout or semantic changes ripple widely; several magic thresholds and defaults are encoded here rather than derived; duplicated antenna-diversity constants also appear in `phy_shim.h`.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/rate.c`
- Purpose: holds static rate metadata and rate-set manipulation logic, including default supported rates, MCS tables, RX ratespec computation, and hardware filtering.
- Key symbols: `rate_info[]` maps legacy rates to PHY properties; `mcs_table[]` maps MCS index to 20/40 MHz and SGI bitrates plus PHY control byte; static `legacy_phycfg_table`; exported default ratesets such as `cck_ofdm_mimo_rates`, `ofdm_rates`, `cck_rates`.
- Dependencies/integration: depends on `d11.h`, `pub.h`, `rate.h`, and utilities like `setbit/clrbit`; feeds capability negotiation and TX/RX control generation across the driver.
- Risks/study notes: many tables are positional and firmware/PHY-specific; `brcms_c_rateset_mcs_upd()` only clears `mcs[i]` for byte indices `i >= txstreams`, which is easy to misread as stream-level filtering rather than per-byte bitmap truncation; `brcms_c_compute_rspec()` silently falls through on unsupported frame types.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/rate.h`
- Purpose: publishes rate tables, ratespec bit layout, inline helpers for rate interpretation, and rate-set function prototypes.
- Key symbols: `struct brcms_mcs_info`; `RSPEC_*` bit masks; inline helpers such as `mcs_2_rate()`, `rspec_get_bw()`, `rspec2rate()`, `is_ofdm_rate()`, `is_cck_rate()`, `ofdm_phy2mac_rate()`, `cck_phy2mac_rate()`.
- Dependencies/integration: includes `d11.h` and `phy_hal.h`; callers use it to interpret RX/TX PHY metadata and negotiate/filter ratesets.
- Risks/study notes: `is_ofdm_rate()` relies on `rate_info` encoding `BRCMS_RATE_FLAG` as an OFDM marker, which is separate from “basic rate” meaning elsewhere; this header is critical for on-wire PHY encoding semantics, so bitfield misunderstandings propagate broadly.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/scb.h`
- Purpose: defines the station control block and AMPDU per-station/per-TID state.
- Key symbols: `SCB_*` capability flags, `SCB_MAGIC`, `struct scb_ampdu_tid_ini` with per-sequence retry counters, `struct scb_ampdu`, and `struct scb` with duplicate tracking (`seqctl`) and software TX sequence numbers (`seqnum`).
- Dependencies/integration: depends on 802.1D priority count (`NUMPRIO`) from `defs.h`; used by transmission/aggregation code to keep peer-local state.
- Risks/study notes: this is state-only, not behavior; fixed-size AMPDU arrays imply static memory cost per peer and no runtime resizing; `magic` suggests runtime validation elsewhere.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/stf.c`
- Purpose: manages spatial transmit formatting: antenna/core selection, chain count changes, STBC/SISO/CDD policy, and temperature-driven TX-chain throttling.
- Key symbols: `txcore_default[]`; `brcms_c_tempsense_upd()`, `brcms_c_stf_ss_algo_channel_get()`, `brcms_c_stf_txchain_set()`, `brcms_c_stf_ss_update()`, `brcms_c_stf_phy_chain_calc()`, and helper `_brcms_c_stf_phy_txant_upd()`.
- Dependencies/integration: depends on PHY HAL, channel macros, rate helpers, `main.h`, and low-level MAC helpers like `brcms_b_txant_set()`; updates beacon/probe response behavior when STBC/RX/TX-ant settings change.
- Risks/study notes: many rules are PHY-revision-specific, especially NPHY rev 3-6 handling; `force` parameter in `brcms_c_stf_txchain_set()` is unused in visible code; chain and antenna semantics vary between legacy and 11n PHYs, so this file is a key place to study hardware-specific behavior.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/stf.h`
- Purpose: STF public interface for attach/detach and runtime antenna/chain/STBC helpers.
- Key symbols: prototypes for `brcms_c_stf_attach`, `brcms_c_tempsense_upd`, `brcms_c_stf_txchain_set`, `brcms_c_stf_stbc_rx_set`, and PHY-header TX antenna selection helpers.
- Dependencies/integration: includes `types.h`; consumed by brcmsmac core when configuring PHY/MAC TX behavior.
- Risks/study notes: most semantic detail is only in `stf.c`; callers need to know band/PHY state is already initialized before using these routines.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/types.h`
- Purpose: base internal type/config header for brcmsmac, bundling board flags, supported core/PHY revision masks, revision-test macros, logging helpers, and forward declarations.
- Key symbols: board flag sets `BFL_*` / `BFL2_*`; compile-time support masks `D11CONF`, `NCONF`, `LCNCONF`, `SSLPNCONF`; revision predicates like `NREV_GE`, `D11REV_LT`, `PHYTYPE_IS`; `BRCMS_ISNPHY` / `BRCMS_PHY_11N_CAP`; `CEIL`.
- Dependencies/integration: included nearly everywhere in brcmsmac; bridges Linux types/IO and driver-specific compile-time hardware gating.
- Risks/study notes: `CONF_RANGE(config, low, hi)` uses `high` instead of `hi`, which is a visible typo/bug if this macro is ever used; revision macros mix compile-time masks with runtime values, so unsupported revisions can be compiled out in non-obvious ways.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/ucode_loader.c`
- Purpose: populates and frees a `brcms_ucode` aggregate by loading named firmware/init-value blobs from the external ucode loader interface.
- Key symbols: local enum assigns integer indices to each required blob; `brcms_ucode_data_init()` performs a chained load sequence with short-circuit error propagation; `brcms_ucode_data_free()` frees every buffer field.
- Dependencies/integration: depends on `ucode_loader.h` and external functions `brcms_check_firmwares`, `brcms_ucode_init_buf`, `brcms_ucode_init_uint`, `brcms_ucode_free_buf`; this is the driver-side bridge between firmware packaging and runtime initialization data.
- Risks/study notes: initialization is linear and partially side-effecting, so callers must use the paired free path after failure; the enum ordering is effectively part of the loader ABI.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/ucode_loader.h`
- Purpose: declares the firmware/init-data container and loader/free helpers.
- Key symbols: firmware size bounds `MIN_FW_SIZE` / `MAX_FW_SIZE`, `UCODE_LOADER_API_VER`, and `struct brcms_ucode` with init tables and firmware blobs for LCN and N PHY variants.
- Dependencies/integration: includes `types.h` for forward declarations; shared by code that consumes initialized microcode tables and the loader backend.
- Risks/study notes: the struct mixes different element types (`struct d11init *`, `__le32 *`, `u32 *`, `size_t`), so correct interpretation depends entirely on field-specific conventions from the loader.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmutil/Makefile`
- Purpose: Kbuild fragment for the shared Broadcom utility library.
- Key symbols/configuration: adds `-I $(src)/../include`; builds `brcmutil.o` from `utils.o` and `d11.o` when `CONFIG_BRCMUTIL` is enabled.
- Dependencies/integration: this is the common utility layer consumed by Broadcom wireless drivers under `brcm80211`.
- Risks/study notes: include-path injection shows the utilities are tightly coupled to the shared `include/` directory rather than self-contained.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmutil/d11.c`
- Purpose: implements encoding/decoding of Broadcom `chanspec` formats for D11N and D11AC firmware IO types.
- Key symbols: helpers `d11n_sb()`, `d11n_bw()`, `d11ac_bw()`; encoders `brcmu_d11n_encchspec()` / `brcmu_d11ac_encchspec()`; decoders `brcmu_d11n_decchspec()` / `brcmu_d11ac_decchspec()`; `brcmu_d11_attach()` installs function pointers based on `io_type`.
- Dependencies/integration: uses format definitions from `brcmu_d11.h`, generic helpers from `brcmu_utils.h`, and channel spacing constants from `brcmu_wifi.h`.
- Risks/study notes: invalid formats trigger `WARN_ON`/`WARN_ONCE` but often leave partially filled output; 80+80 MHz is explicitly unsupported in the decoder path.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmutil/utils.c`
- Purpose: shared packet-buffer, packet-queue, and revision-string utilities for Broadcom wireless drivers.
- Key symbols: SKB alloc/free wrappers `brcmu_pkt_buf_get_skb()` / `brcmu_pkt_buf_free_skb()`; packet queue operations `brcmu_pktq_*`; string formatters `brcmu_boardrev_str()` and `brcmu_dotrev_str()`; debug-only dump helpers.
- Dependencies/integration: depends on Linux SKB APIs and `brcmu_utils.h`; exported symbols form a reusable support library for multiple Broadcom drivers.
- Risks/study notes: `pq->hi_prec` is only lazily corrected in some paths, so code that reads it must tolerate staleness; `brcmu_pktq_pflush()` ignores its `dir` parameter in visible code; queue routines assume callers enforce locking if used concurrently.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/brcm_hw_ids.h`
- Purpose: shared catalog of Broadcom/Cypress vendor IDs, chip IDs, and device IDs across buses.
- Key symbols: USB/PCI vendor IDs, large sets of `BRCM_CC_*_CHIP_ID`, USB/PCIe device IDs, and older `brcmsmac` IDs such as `BCM4313_D11N2G_ID`.
- Dependencies/integration: included by code that matches hardware identity at probe time or specializes behavior by chip family.
- Risks/study notes: this is pure constants, but it is effectively part of hardware support scope; duplicate-looking IDs with different naming reflect packaging/bus distinctions rather than aliases guaranteed to be interchangeable.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/brcmu_d11.h`
- Purpose: shared definition of Broadcom D11 channel-specification formats and generic channel translation structs.
- Key symbols: D11N/D11AC chanspec masks and values, `enum brcmu_chan_bw`, `enum brcmu_chan_sb`, `struct brcmu_chan`, `struct brcmu_d11inf`, and `brcmu_d11_attach()`.
- Dependencies/integration: paired directly with `brcmutil/d11.c`; used wherever firmware-facing chanspec packing/unpacking is needed.
- Risks/study notes: `BRCMU_CHAN_SB_NONE` is `-1` in the enum, so code must treat sideband carefully before packing; the bit layout is firmware-ABI-critical.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/brcmu_utils.h`
- Purpose: shared utility header exposing packet queue structures/APIs, bit helpers, mask helpers, spin-wait macro, and revision-string APIs.
- Key symbols: `SPINWAIT`, bit macros `setbit/clrbit/isset`, `struct pktq_prec`, `struct pktq`, `pktq_*` inline queries, `brcmu_maskset16/32`, `brcmu_maskget16/32`.
- Dependencies/integration: included across Broadcom wireless code; the `.c` implementation for queue/string helpers lives in `brcmutil/utils.c`.
- Risks/study notes: bit macros operate on raw byte arrays and do not bounds-check; `SPINWAIT` performs busy waits with caller-managed post-checking, so misuse can cause long CPU spins.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/brcmu_wifi.h`
- Purpose: common wireless constants for channels, bands, rates, chanspec helpers, bandwidth capability flags, security/auth bitmaps, and selected 802.11 limits.
- Key symbols: channel spacing constants, `WL_CHANSPEC_*` masks, `CHSPEC_*` query macros, inline helpers like `lower_20_sb()`, `ch20mhz_chspec()`, legacy rate values (`BRCM_RATE_*`), `MCSSET_LEN`, crypto/auth constants, and HT RX STBC capability values.
- Dependencies/integration: this is a foundational shared header used by both Broadcom utility code and brcmsmac driver logic.
- Risks/study notes: it mixes low-level on-wire/channel encoding with policy-style capability bits, so it has very broad blast radius; several macros assume 16-bit legacy chanspec format rather than newer generalized representations.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/chipcommon.h`
- Purpose: register map and bit definitions for the Broadcom ChipCommon core, including PMU register block used by brcmsmac.
- Key symbols: `struct chipcregs` MMIO layout; `CHIPCREGOFFS(field)`; chip ID/capability/PMU bit masks; `PMU_MAX_TRANSITION_DLY`; save/restore and retention-related definitions.
- Dependencies/integration: included by PMU and SoC-facing code performing BCMA MMIO against ChipCommon.
- Risks/study notes: layout correctness is ABI-critical for MMIO; many fields are revision-dependent and comments encode those constraints, so blindly accessing registers by corerev/pmurev would be risky.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/defs.h`
- Purpose: small shared definitions header for bus types, generic control constants, priorities, band enums, debug bitmasks, and a few driver command IDs.
- Key symbols: `OFF/ON/AUTO`, `PRIO_8021D_*`, `NUMPRIO`, `WL_NUMRATES`, `BRCM_BAND_*`, debug levels `BRCM_DL_*`, `PM_*`, and `PAD` concatenation macro.
- Dependencies/integration: widely included by Broadcom code as a low-level constants header.
- Risks/study notes: this file is light on typing, so many plain integers become implicit protocol/config values elsewhere; command IDs such as `BRCM_SET_CHANNEL` are opaque without the consumer code.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/soc.h`
- Purpose: defines a few shared SoC/core-control status flags.
- Key symbols: `SI_ENUM_BASE_DEFAULT`, common core control flags `SICF_*`, and common core status flags `SISF_*`.
- Dependencies/integration: used by low-level core-reset/clock/power code such as PMU or bus/core management.
- Risks/study notes: tiny header, but values are hardware-facing and must match actual core register semantics exactly.

## `sources/bpf-next/drivers/net/wireless/intel/Kconfig`
- Purpose: top-level Kconfig menu entry for Intel wireless drivers.
- Key symbols/configuration: `config WLAN_VENDOR_INTEL` defaults to `y`; conditional `source` lines include `ipw2x00`, `iwlegacy`, and `iwlwifi` subtrees.
- Dependencies/integration: purely build configuration; it gates whether Intel-specific driver questions appear in `menuconfig`.
- Risks/study notes: saying `N` only hides submenu prompts, as the help text explicitly notes; no code behavior is defined here beyond config visibility.

## `sources/bpf-next/drivers/net/wireless/intel/Makefile`
- Purpose: Kbuild dispatch for Intel wireless subdirectories.
- Key symbols/configuration: maps `CONFIG_IPW2100` and `CONFIG_IPW2200` to `ipw2x00/`, `CONFIG_IWLEGACY` to `iwlegacy/`, and `CONFIG_IWLWIFI` / `CONFIG_IWLMEI` to `iwlwifi/`.
- Dependencies/integration: this is the build-time link between Kconfig symbols and directory compilation.
- Risks/study notes: `iwlwifi/` is built for two distinct symbols, so consumers need to inspect that subtree to understand how `IWLMEI` reuses it.

## `sources/bpf-next/drivers/net/wireless/intel/ipw2x00/Kconfig`
- Purpose: defines config options for legacy Intel `ipw2100`, `ipw2200`, and shared `libipw`.
- Key symbols/configuration: `IPW2100`, `IPW2200`, monitor/debug/QoS/radiotap/promiscuous options, plus `LIBIPW` and `LIBIPW_DEBUG`; dependencies include `PCI`, `CFG80211`, firmware loader, WEXT, crypto, and CRC32.
- Dependencies/integration: governs which old Intel drivers and the deprecated shared 802.11 stack are compiled; help text documents firmware requirements and recommends module builds due to firmware timing.
- Risks/study notes: this is explicitly legacy/deprecated territory; several options enlarge modules significantly or enable monitoring interfaces with changed runtime behavior.

## `sources/bpf-next/drivers/net/wireless/intel/ipw2x00/Makefile`
- Purpose: Kbuild rules for the legacy Intel `ipw2x00` directory.
- Key symbols/configuration: builds `ipw2100.o`, `ipw2200.o`, and `libipw.o`; `libipw` is a multi-object composite from transmit, receive, wireless extension, geography, spy, and crypto sources.
- Dependencies/integration: tied directly to the `CONFIG_*` symbols declared in the sibling Kconfig.
- Risks/study notes: the object list shows `libipw` is a standalone shared stack rather than a thin helper, which matches its Kconfig deprecation note.

## `sources/bpf-next/drivers/net/wireless/intel/ipw2x00/ipw.h`
- Purpose: minimal shared header exposing supported cipher suites for the legacy Intel drivers.
- Key symbols: `ipw_cipher_suites[]` contains WEP40, WEP104, TKIP, and CCMP.
- Dependencies/integration: includes `linux/ieee80211.h`; likely used when registering wiphy cipher capabilities.
- Risks/study notes: notable for what is absent as much as present: no newer suites such as GCMP/SAE-related definitions are exposed here, matching the age of this driver family.
