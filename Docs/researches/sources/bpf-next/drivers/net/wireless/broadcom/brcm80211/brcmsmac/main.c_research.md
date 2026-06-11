# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/main.c

Source group: `group-002789-7c3e39a3a016`
Grouped report: `Docs/researches/groups/group-002789-7c3e39a3a016_research.md`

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
