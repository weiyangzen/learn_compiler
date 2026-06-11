# Research: sources/bpf-next/drivers/net/wireless/ath/wcn36xx/dxe.h

Source group: `group-002767-97b2f1961065`
Grouped report: `Docs/researches/groups/group-002767-97b2f1961065_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/dxe.h`
- Purpose: hardware-facing DXE DMA contract for the driver. It defines descriptor/control bitfields, channel/register offsets, default per-channel programming, ring metadata, and the public DXE function prototypes.
- Important symbols/config: `WCN36xx_DXE_CTRL_*` and `WCN36xx_DXE_CH_CTRL_*` encode descriptor vs channel control words; `WCN36XX_DXE_CTRL_{TX,RX}_{L,H}` and `WCN36XX_DXE_CH_DEFAULT_CTL_*` are the canned values the implementation is expected to write; register/offset macros such as `WCN36XX_DXE_REG_CTL_*`, `WCN36XX_DXE_CH_*_ADDR_*`, `WCN36XX_DXE_INT_*` map the MMIO layout; channel sizing is fixed by `enum wcn36xx_dxe_ch_desc_num`.
- Data model: `struct wcn36xx_dxe_desc` is the packed on-device descriptor; `struct wcn36xx_dxe_ctl` is the host-side control/ring node tying descriptors to `sk_buff` and BD buffers; `struct wcn36xx_dxe_ch` stores per-channel ring state and precomputed register values; `struct wcn36xx_dxe_mem_pool` models DMA-backed BD storage.
- Dependencies/integration: includes `wcn36xx.h`; depends on kernel DMA, SKB, spinlock, and bitfield helpers. `main.c` uses the exported DXE lifecycle and flush APIs in start/stop/tx paths, so this header is the DMA-side contract between mac80211 glue and the unseen DXE implementation.
- Risks/study notes: multiple hardcoded magic values remain, including the explicit `TODO` in `WCN36XX_DXE_WQ_TX_{L,H}`; endianness/swap bits are critical and split between descriptor and channel control; `desc_phy_addr` is `unsigned int`, suggesting 32-bit DMA assumptions; the register map is variant-sensitive (`RIVA` vs `PRONTO` offsets, `is_pronto_v3` workqueue selection), so ABI drift across chip revisions is a real maintenance risk.
