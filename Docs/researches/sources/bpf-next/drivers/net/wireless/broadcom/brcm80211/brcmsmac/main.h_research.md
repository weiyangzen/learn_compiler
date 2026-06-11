# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/main.h

Source group: `group-002789-7c3e39a3a016`
Grouped report: `Docs/researches/groups/group-002789-7c3e39a3a016_research.md`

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
