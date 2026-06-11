# Research: sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-regs.h

Source group: `group-002175-9199877a5cba`
Grouped report: `Docs/researches/groups/group-002175-9199877a5cba_research.md`

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-regs.h`
- Purpose: authoritative register and bitfield map for the SOLO6x10 hardware block set.
- Important symbols/config:
  - Covers system, DMA, IRQ, P2M, video input/output, motion, encoder/decoder, GPIO, I2C, UART, timers, audio, and watchdog registers.
  - Includes the external SDRAM layout via `#include "solo6x10-offsets.h"`.
  - Macros encode field composition, e.g. `SOLO_P2M_*`, `SOLO_VI_*`, `SOLO_VE_*`, `SOLO_AUDIO_*`.
- Dependencies/integration:
  - Nearly every source file in the SOLO subtree consumes these definitions.
  - This header is the hardware ABI boundary for register programming.
- Risks:
  - A large fraction of the driver is built from these macros; a bad shift/mask here propagates everywhere.
  - Comments note undocumented or poorly documented bits, especially around DMA and video.
- Study notes:
  - Good starting point when tracing a register write from higher-level code back to hardware behavior.
