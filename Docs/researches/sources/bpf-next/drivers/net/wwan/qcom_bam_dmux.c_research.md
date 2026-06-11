# Research: sources/bpf-next/drivers/net/wwan/qcom_bam_dmux.c

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/qcom_bam_dmux.c`
- Purpose: Qualcomm BAM-DMUX raw-IP WWAN network driver using DMAEngine plus SMEM state lines for remote power-control handshake.
- Important symbols/configuration: `BAM_DMUX_NUM_CH`, `BAM_DMUX_NUM_SKB`, `struct bam_dmux`, per-packet `struct bam_dmux_hdr`; TX path queues DMA-mapped skbs and uses runtime PM wakeup work for deferred TX; RX path parses DMUX commands `DATA/OPEN/CLOSE` and dynamically registers per-channel netdevices.
- Dependencies/integration: integrates DMAEngine, runtime PM, Qualcomm SMEM state bits (`pc`/`pc-ack`), platform IRQs, and raw-IP netdevices. `bam_dmux_runtime_resume()` is the key power-state handshake with the remote side.
- Risks/study notes: correctness is power-state-heavy; deferred TX uses a bitmask of pending ring entries, so slot reuse timing matters; RX accepts unknown non-IP payloads as `ETH_P_MAP`; channel open can create netdevices lazily from workqueue context.
