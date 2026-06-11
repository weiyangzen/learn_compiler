# Research: sources/bpf-next/include/linux/soc/qcom/geni-se.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/qcom/geni-se.h`
- Purpose: public register map, helpers, and runtime API for Qualcomm GENI serial engines.
- Important symbols: transfer/protocol enums, `struct geni_se`, ICC path structs, extensive register/bit definitions, inline helpers for protocol reads, command setup/cancel/abort, and FIFO depth/width queries, plus non-inline resource/DMA/ICC/firmware APIs.
- Dependencies/integration: active only with `CONFIG_QCOM_GENI_SE`; uses MMIO, clocks, interconnect paths, DMA mapping, and parent wrapper context. FIFO-depth helpers branch on QUP hardware version via `geni_se_get_qup_hw_version()`.
- Risks/study notes: many helpers directly program sequencer registers, so they are order-sensitive and protocol-agnostic by design. Version-aware FIFO depth decoding is easy to get wrong elsewhere; this header centralizes that rule.
