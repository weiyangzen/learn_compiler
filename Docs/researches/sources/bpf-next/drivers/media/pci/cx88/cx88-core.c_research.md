# Research: sources/bpf-next/drivers/media/pci/cx88/cx88-core.c

Source group: `group-002162-0f0fb74e9c77`
Grouped report: `Docs/researches/groups/group-002162-0f0fb74e9c77_research.md`

## `sources/bpf-next/drivers/media/pci/cx88/cx88-core.c`
- Purpose: shared runtime core for cx88 devices: DMA/RISC generation, SRAM channel programming, interrupt handling, reset/shutdown, video norm/scaling, and shared core lifetime management.
- Important symbols: RISC builders `cx88_risc_field`, `cx88_risc_buffer`, `cx88_risc_databuffer`; static SRAM map `cx88_sram_channels[]`; `cx88_sram_channel_setup` and debug dump helpers; IRQ helpers `cx88_core_irq`, `cx88_print_irqbits`, `cx88_wakeup`; device state control `cx88_shutdown`, `cx88_reset`; video programming `cx88_set_scale`, `cx88_set_tvnorm`, `set_pll`, `set_tvaudio`; shared-instance lifetime `cx88_core_get`/`cx88_core_put`.
- Dependencies: shared register macros and board/input metadata from `cx88.h`, DMA coherent allocation, vb2 buffer completion, V4L2 control/device infrastructure, plus IR/I2C helper hooks implemented elsewhere.
- Integration role: every higher-level module in this subset depends on it. ALSA uses CH25 audio DMA, DVB/blackbird use CH28 transport DMA, analog video uses CH21-24, and board setup/lifetime paths share the same `cx88_core`.
- Risks: DMA programming is page-boundary sensitive and encoded manually; many helpers assume valid MMIO and a stable `core`; `cx88_set_tvnorm()` refuses changes while capture queues are busy; audio DMA helpers intentionally no-op if ALSA already owns downstream DMA.
- Study notes: understand `cx88_sram_channels[]` first, then how `cx88_risc_*` emits programs, then how `cx88_sram_channel_setup()` binds those programs to hardware. That explains most other files.
