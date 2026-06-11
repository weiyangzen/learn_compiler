# Research: sources/bpf-next/drivers/watchdog/sbc_epx_c3.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/sbc_epx_c3.c`
- Purpose/integration: minimal miscdevice watchdog for WinSystems EPX-C3 using two fixed I/O ports for enable/disable and pet.
- Key symbols/config: `EPXC3_WATCHDOG_CTL_REG` and `EPXC3_WATCHDOG_PET_REG`; only one-second timeout is exposed (`WATCHDOG_TIMEOUT 1`); ioctl supports enable/disable/keepalive/gettimeout.
- Risks/study notes: no probing exists, so module must only be used on known hardware; open state is tracked by a plain integer `epx_c3_alive` without atomic bitops; no magic close, stop depends only on `nowayout`.
