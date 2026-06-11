# Research: sources/bpf-next/drivers/media/dvb-frontends/si2165_priv.h

Source group: `group-002120-0f3a1b48ea08`
Grouped report: `Docs/researches/groups/group-002120-0f3a1b48ea08_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/si2165_priv.h`
- Purpose: private Si2165 definitions: firmware filename, internal config mirror, statistics constants, and register map.
- Important symbols/config:
  - `SI2165_FIRMWARE_REV_D` selects firmware for rev-D hardware.
  - `struct si2165_config` mirrors platform data after probe.
  - `STATISTICS_PERIOD_*` constants define BER sampling windows.
  - Large `REG_*` list is the symbolic register namespace for the implementation.
- Dependencies/integration:
  - Included only by `si2165.c`.
- Risks:
  - As with other private register headers, enum correctness is foundational.
- Study notes:
  - Useful as a glossary when following firmware upload and mode programming.
