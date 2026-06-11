# Research: sources/bpf-next/drivers/gpib/agilent_82350b/agilent_82350b.c

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/gpib/agilent_82350b/agilent_82350b.c`
Purpose: GPIB board driver for Agilent/HP 82350A/82350B/82351A cards, combining TMS9914 protocol logic with board-specific PCI/MMIO, FIFO acceleration, SRAM/BORG handling, and interrupt processing.

Important symbols: accelerated data paths are `agilent_82350b_accel_read()` / `_write()`, which use SRAM/FIFO streaming and wait queues around `EVENT_STATUS_REG` bits. `agilent_82350b_generic_attach()` identifies supported PCI devices, maps model-specific BARs, loads 82350A firmware through the BORG/PLX path if needed, tests SRAM, requests IRQs, initializes registers, and brings the TMS9914 online. Most GPIB operations are wrappers that delegate to `tms9914_*` helpers via the embedded `tms9914_priv`.

Dependencies/integration: heavily depends on helper layers from `tms9914.h`, `gpibP.h`, PCI APIs, PLX9050 register definitions, and board-private register definitions from the companion header. It registers two GPIB interfaces: accelerated and unaccelerated.

Risks/study notes: attach error paths look incomplete in places because mapped BARs/regions may leak if later steps fail before `detach()` runs. 82350A startup is firmware-sensitive: `config->init_data` must exist and have exact expected length. FIFO logic deliberately falls back to single-byte TMS9914 paths for corner cases like EOS detection or final-byte handling.
