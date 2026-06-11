# Research: sources/bpf-next/drivers/i2c/busses/i2c-stm32.h

Source group: `group-001915-14c1e1653c46`
Grouped report: `Docs/researches/groups/group-001915-14c1e1653c46_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-stm32.h`
- Purpose: Shared header for STM32 I2C DMA support and speed enum definitions.
- Important symbols/config: `enum stm32_i2c_speed` defines standard/fast/fast-plus modes; `struct stm32_i2c_dma` carries TX/RX channels, active channel, mapped buffer metadata, transfer/data directions, and a completion object; prototypes expose request/free/prepare helpers.
- Dependencies/integration: Pulls in DMA direction, DMAEngine, and DMA mapping headers; included by STM32 controller drivers that need common DMA plumbing.
- Risks/study notes: The header only models DMA transport state, not higher-level I2C message semantics; ownership of mapping lifetime and callback completion stays with the caller.
