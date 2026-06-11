# Research: sources/bpf-next/include/linux/mfd/lochnagar2_regs.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/lochnagar2_regs.h`
Purpose: Lochnagar2-specific register map with a much broader routing surface than Lochnagar1, covering AIFs, clocks, many GPIO mux endpoints, channel status, resets, analogue path controls, SPDIF, current monitor, regulators, and soundcard AIF control. Important symbols: common AIF/clock enable-direction-source masks, extensive GPIO source registers, channel status/source fields, analogue-path update/status bits, IMON control/data fields, power and regulator enable/VSEL fields, and reset bits. Dependencies/integration: consumed by Lochnagar2 board/control drivers over the shared `struct lochnagar` regmap. Risks/study notes: the register space is large and largely table-like, so address-generation tables in implementation code are likely critical. The explicit analogue-path update handshake bits suggest writes must be committed and possibly polled, matching the mutex in the core header.
