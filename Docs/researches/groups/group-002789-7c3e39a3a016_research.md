## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/main.c`
Purpose: primary implementation file for the `brcmsmac` soft-MAC driver core. It owns device attach/detach, hardware bring-up/down, DMA/FIFO setup, interrupt and DPC handling, channel/band switching, ucode/shared-memory programming, TX header construction, RX status translation, beacon/probe-response template management, and policy glue between `bcma` hardware access, PHY helpers, and `mac80211`.

- Important symbols/configuration:
  - Large hardware/PHY timing and protocol constant block at top: EDCF defaults, PHY slot/SIFS/preamble times, FIFO sizes, retry defaults, `xmtfifo_sz` per core revision, `TX_HEADROOM`, `RXBND`, `TXSBND`.
  - Allocation/lifetime helpers: `brcms_c_attach_malloc()`, `brcms_c_detach_mfree()`, `brcms_b_attach()`, `brcms_b_detach()`, `brcms_c_attach()`, `brcms_c_detach()`.
  - Core state transitions: `brcms_c_up()`, `brcms_c_down()`, `brcms_b_hw_up()`, `brcms_b_up_prep()`, `brcms_b_up_finish()`, `brcms_b_bmac_down_prep()`, `brcms_b_down_finish()`, `brcms_b_corereset()`, `brcms_c_coredisable()`.
  - Interrupt/data path: `brcms_c_isr()`, `brcms_c_intrsupd()`, `brcms_c_dpc()`, `wlc_intstatus()`, `brcms_b_txstatus()`, `brcms_c_dotxstatus()`, `brcms_b_recv()`, `brcms_c_recv()`.
  - TX descriptor/rate logic: `brcms_c_d11hdrs_mac80211()`, `mac80211_wlc_set_nrate()`, `brcms_c_compute_plcp()`, `brcms_c_compute_frame_dur()`, `brcms_c_rspec_to_rts_rspec()`, `brcms_c_phytxctl1_calc()`.
  - Shared-memory and ucode plumbing: `brcms_b_read_shm()`, `brcms_b_write_shm()`, `brcms_b_copyto_objmem()`, `brcms_b_copyfrom_objmem()`, `brcms_ucode_download()`, `brcms_c_write_inits()`, `brcms_c_ucode_bsinit()`.
  - Band/channel/beacon control: `brcms_b_set_chanspec()`, `brcms_c_set_chanspec()`, `brcms_b_setband()`, `brcms_c_setband()`, `brcms_c_update_beacon()`, `brcms_c_update_probe_resp()`.

- Dependencies:
  - Kernel/network stack: `cfg80211`, `mac80211`, `sk_buff`, `ieee80211_tx/rx_status`.
  - Bus/hardware access: `bcma_*`, `ai_*`, chipcommon/chip ID helpers, PCI/SPROM reads.
  - Local driver modules: rate control tables, SCB handling, PHY HAL, channel manager, antenna selection, STF, AMPDU, DMA, ucode loader, trace/debug helpers.
  - Heavy reliance on SHM/register offset macros from included Broadcom headers (`D11REGOFFS`, `M_*`, `SICF_*`, `MCTL_*`, `MI_*`, `TXS_*`, etc.).

- Integration role:
  - This is the hub file tying together low-level hardware control and upper-layer `mac80211` operations.
  - It mirrors state across `brcms_c_info`, `brcms_hardware`, per-band structs, and ucode SHM; many helpers update both software shadow state and hardware registers.
  - It translates mac80211 TX requests into Broadcom `d11txh` descriptors and translates RX DMA frames into `ieee80211_rx_status`.
  - It also serves as the compatibility gate for supported cores/PHYs/devices via `brcms_c_chipmatch*()`, `brcms_c_isgoodchip()`, and per-corerev ucode/init selection.

- Risks:
  - State duplication is extensive: current band/chanspec/retry limits/MHF/maccontrol exist in both software and hardware shadows, so ordering bugs are easy.
  - Clock/reset discipline is fragile. Many paths assume `clk`, `sbclk`, MAC suspend depth, and wake overrides are correct before touching SHM or registers.
  - TX/RX logic is index-sensitive: AC↔FIFO mappings, fallback rate accounting, DMA descriptor ownership, and mixed endianness conversions are all manual.
  - Hardware support is revision-specific and sparse: unsupported core/PHY combinations mostly log errors, so extending this file requires careful audit of corerev/PHY conditionals.
  - `brcms_c_d11hdrs_mac80211()` is dense and policy-heavy; RTS/CTS, MIMO/STBC, preamble, bandwidth, TXOP, and fragment duration logic are intertwined.
  - Error handling is inconsistent in severity: some failures only warn/log, while others trigger `brcms_fatal_error()` or teardown.

- Study notes:
  - Read in lifecycle order: `brcms_c_attach()` -> `brcms_b_attach()` -> `brcms_c_up()` -> `brcms_c_init()` -> ISR/DPC/TX/RX paths -> `brcms_c_down()`/`brcms_c_detach()`.
  - Track the split between high-level `brcms_c_*` and low-level `brcms_b_*`; the former usually coordinates policy and mac80211 state, the latter usually touches hardware.
  - SHM usage is central. Understanding rate tables, beacon/probe templates, retry limits, and ucode flags requires following `M_*` offsets.
  - The file implicitly documents driver architecture: DMA rings per FIFO, shared ucode templates, dual-band shadow state, and PHY-specific behavior selected by corerev/phyrev.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/main.h`
Purpose: central private header for `brcmsmac` main driver state. It defines driver-wide constants, bitfield helpers, queue/FIFO and retry limits, wake-override flags, protection/STF/band/core/hardware/common state structs, and the public prototypes exported from `main.c`.

- Important symbols/configuration:
  - Core constants: `BRCMS_MAXMODULES`, `BRCMS_MAX_MAC_SUSPEND`, `BRCMS_PRB_RESP_TIMEOUT`, `TXOFF`, `NFIFO`, `MAXCOREREV`, `SW_TIMER_MAC_STAT_UPD`.
  - Bitfield helpers used throughout the driver: `BITFIELD_MASK`, `GFIELD`, `SFIELD`.
  - TX frame ID layout: `TXFID_*` masks/shifts.
  - Power/clock override flags: `BRCMS_WAKE_OVERRIDE_*`, `BRCMS_PLLREQ_*`.
  - Interrupt masks: `I_ERRORS`, `DEF_RXINTMASK`, `DEF_MACINTMASK`.
  - Key state structs:
    - `struct brcms_protection`: 11g/11n protection policy and override knobs.
    - `struct brcms_stf`: antenna/chain/STBC/LDPC/single-stream transmit configuration.
    - `struct brcms_core`: per-core DMA availability and MAC-stat snapshot.
    - `struct brcms_band` and `struct brcms_hw_band`: parallel high-level and hardware-band state.
    - `struct brcms_hardware`: low-level device, DMA, clock, corerev, PHY, FIFO, and reset state.
    - `struct brcms_c_info`: main driver state aggregate used across almost all code paths.
    - `struct brcms_bss_cfg` and `enum brcms_bss_type`: active interface/BSS configuration.
  - Capability macros: `BRCMS_STF_SS_STBC_TX`, `BRCMS_STBC_CAP_PHY`, `BRCMS_SGI_CAP_PHY`, `BRCMS_CHAN_*`.

- Dependencies:
  - Pulls in Linux Ethernet helpers plus local driver types from `types.h`, `d11.h`, and `scb.h`.
  - Struct members reference external types from other subsystems/modules: `dma_pub`, `si_pub`, `bcma_device`, `phy_shim_info`, `shared_phy`, `brcms_phy_pub`, `ampdu_info`, `antsel_info`, `brcms_cm_info`, `brcms_timer`, `wiphy`, `ieee80211_vif`, `sk_buff`.

- Integration role:
  - Establishes the private ABI between `main.c` and the rest of the driver subtree.
  - Encodes how the driver separates policy state (`brcms_c_info`) from hardware shadow state (`brcms_hardware`) and per-band state (`brcms_band` / `brcms_hw_band`).
  - Prototype list exposes the subset of core routines other modules can call for PHY, SHM, channel, TXFIFO, beacon, and wake-control operations.

- Risks:
  - Multiple structs intentionally mirror similar fields (`band`, `hw_band`, `hardware`, `common`) which increases synchronization burden.
  - Many semantics are encoded in comments and macro conventions rather than type safety, especially around bitfields, queues, and override flags.
  - Fixed-size arrays (`NFIFO`, `MAXBANDS`, `MAX_STREAMS_SUPPORTED + 1`) are assumed widely; mismatches with hardware capabilities would be subtle.
  - The header exposes many internals directly, so changes here can ripple through many source files.

- Study notes:
  - Use this file as the field map while reading `main.c`; most complex functions mutate `brcms_c_info`, `brcms_hardware`, and one of the band structs together.
  - The comments above `brcms_c_info` and related structs are high-value: they define ownership and intended meaning better than the code alone.
  - Pay attention to which fields are software shadows versus hardware-derived values; many helper functions in `main.c` depend on that distinction.
