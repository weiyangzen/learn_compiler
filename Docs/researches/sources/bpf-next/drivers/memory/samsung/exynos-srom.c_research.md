# Research: sources/bpf-next/drivers/memory/samsung/exynos-srom.c

Source group: `group-002275-5680cdcfbbcb`
Grouped report: `Docs/researches/groups/group-002275-5680cdcfbbcb_research.md`

## `sources/bpf-next/drivers/memory/samsung/exynos-srom.c`
Purpose: platform driver for Exynos SROM controller. It configures external memory banks from DT child nodes and preserves controller state across suspend/resume.

Important symbols/configuration:
- `struct exynos_srom` holds the MMIO base plus a register snapshot buffer.
- `exynos_srom_configure_bank()` parses child-node properties: `reg`, `reg-io-width`, `samsung,srom-page-mode`, `samsung,srom-timing`.
- Bank configuration writes packed bitfields into `EXYNOS_SROM_BW` and per-bank `BCx` timing registers.
- `exynos_srom_save()` / `restore()` snapshot a small fixed register set listed in `exynos_srom_offsets`.

Dependencies/integration:
- Depends on DT child nodes describing external devices/banks; after successful configuration it calls `of_platform_populate()` to instantiate them.
- Uses `exynos-srom.h` for all field positions.

Risks:
- `bank *= 4` assumes `reg` is a chip-select index fitting the packed BW layout; malformed DT values are only partly validated.
- If any child bank parse fails, the driver still stays resident for suspend/resume but suppresses child probing; this can hide partial configuration problems.
- Register dump allocation uses `kzalloc_objs`, so this code expects newer kernel allocation helpers.

Study notes:
- The driver is intentionally narrow: configure static memory timing once, then mostly act as a state-preserver.
- Suspend/resume behavior matters as much as initial probe because SROM register contents are not assumed persistent.
