# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_if.h

Source group: `group-002469-5f7d2045cdc1`
Grouped report: `Docs/researches/groups/group-002469-5f7d2045cdc1_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_if.h`
- **Purpose:** Declares hardware-interface bitfields, function-type/resource macros, BAR constants, MMIO helper inlines, and exported low-level control APIs.
- **Important symbols/config:** Function attribute decoders (`HINIC_FA*`), MSI-X attribute encoders, BAR IDs, default EQ MSI-X tuning, and topology helpers like `HINIC_HWIF_NUM_AEQS()` / `HINIC_IS_VF()`.
- **Core types:** `struct hinic_func_attr` stores discovered hardware identity/capacity; `struct hinic_hwif` owns mapped BARs and parsed attributes.
- **Integration role:** This header is the low-level ABI lens for virtually all other files. The inline read/write helpers centralize endian conversion for CSR access.
- **Risks/study notes:** Endianness is intentionally inverted through `readl`/`writel` wrappers because device registers are big-endian formatted. The function-type mask is only 1 bit while enum has PF/VF/PPF values, implying encoding is more nuanced elsewhere; worth checking against hardware docs if behavior is odd.
