# Research: sources/bpf-next/drivers/media/dvb-frontends/drxk_map.h

Source group: `group-002115-bfa4686a1ded`
Grouped report: `Docs/researches/groups/group-002115-bfa4686a1ded_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/drxk_map.h`
- Purpose: flat register/bitfield map for the DRX-K hardware blocks. This is effectively the driver’s hardware ABI layer.
- Important symbols/configuration: macros are grouped by functional block: `FEC_*` for transport/FEC output and measurement, `IQM_*` for analog front-end and channel filtering, `OFDM_*` for DVB-T signal-chain control, `QAM_*` for DVB-C control, `SCU_RAM_*` for microcode/shared-RAM commands and parameters, `SIO_*` for top-level clocks, bootloader, HI bridge, and pad registers. Address suffix `__A` denotes register addresses; `__M`, `__B`, `__W`, and `__PRE` encode masks, bit positions, widths, and reset/default values.
- Dependencies: consumed directly by `drxk_hard.c`; no behavior here, only numeric definitions.
- Integration role: decouples the implementation from raw literals and documents how software talks to the chip’s multiple internal processors and datapaths.
- Risks: it is a large preprocessor-only surface with no type checking, so wrong-width writes, mask misuse, or silicon-map drift would fail silently at compile time. Because many names encode hardware-specific semantics, understanding the driver requires reading this alongside the implementation, not in isolation.
- Study notes: for navigation, start with `SCU_RAM_COMMAND__A`, `SIO_HI_RA_RAM_*`, `SIO_CC_*`, `OFDM_SC_RA_RAM_*`, and `QAM_*`; those are the main control planes used by the driver.
