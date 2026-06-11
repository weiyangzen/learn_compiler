# Research: sources/bpf-next/include/linux/soc/airoha/airoha_offload.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/airoha/airoha_offload.h`
- Purpose: public interface for Airoha PPE/NPU offload integration, including packet checks, traffic-control hookup, WLAN messaging, and DMA descriptor layout.
- Important symbols: `struct airoha_ppe_dev` and `struct airoha_npu` expose callback tables; `struct airoha_npu_rx_dma_desc` and `struct airoha_npu_tx_dma_desc` are `__packed` hardware ABI structs; many `NPU_*` masks describe descriptor bitfields; WLAN set/get command enums define firmware message IDs.
- Dependencies/integration: tied to `CONFIG_NET_AIROHA` and `CONFIG_NET_AIROHA_NPU`; when disabled, inline stubs return `NULL`, `0`, or `-EOPNOTSUPP`. Uses `sk_buff`, `spinlock_t`, `work_struct`, `regmap`, DMA addresses, and a forward-declared `airoha_foe_stats`.
- Risks/study notes: inline wrappers dereference ops unconditionally when config is enabled, so returned objects must be fully initialized. `__packed` descriptor layout is ABI-critical; any consumer must match endianness, alignment, and exact mask semantics.
