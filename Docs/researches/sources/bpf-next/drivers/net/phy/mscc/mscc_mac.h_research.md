# Research: sources/bpf-next/drivers/net/phy/mscc/mscc_mac.h

Source group: `group-002697-22c5d80705b2`
Grouped report: `Docs/researches/groups/group-002697-22c5d80705b2_research.md`

## `sources/bpf-next/drivers/net/phy/mscc/mscc_mac.h`
- Purpose: register and bitfield definitions for an MSCC line-side MAC block and related 1588 protocol-mode control.
- Important symbols: `MSCC_MAC_CFG_*` offsets for enable, mode, max length, tagging, loopback, packet formatting, pause handling, sticky status, and 32/40-bit statistics counters; field macros for pause values, preamble/IPG handling, padding/FCS/preamble insertion, and `MSCC_PROC_IP_1588_TOP_CFG_STAT_MODE_CTL_*`.
- Dependencies: another standalone register-map header intended for the MSCC implementation files; relies on standard kernel bit macros.
- Integration role: provides the symbolic layout for configuring MAC behavior and reading MAC statistics, and exposes one visible tie-in to the 1588 top-level protocol mode.
- Risks: like `mscc_fc_buffer.h`, this is low-level hardware ABI material with no guardrails; several counters are split across LSB/MSB registers, so callers must sequence reads correctly in implementation code.
- Study notes: the presence of padding/FCS/preamble control and pause-state registers indicates the line MAC can be tuned for frame adaptation around PHY/MACsec/PTP pipelines.
