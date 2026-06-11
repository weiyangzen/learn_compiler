# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_mhccif.h

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_mhccif.h`
- Purpose: MHCCIF public constants and API declarations.
- Important symbols: `D2H_SW_INT_MASK` selects exception, port-enum, and async-handshake bits that the modem ISR logic cares about; exports mask/set/get/init/read/trigger helpers.
- Dependencies/integration: Includes `t7xx_pci.h` and `t7xx_reg.h`; consumers are PCI/modem state-management code.
- Risks/study notes: `D2H_SW_INT_MASK` is intentionally narrower than all MHCCIF bits; PM acks are handled elsewhere, so readers should not assume it represents every valid D2H interrupt source.
