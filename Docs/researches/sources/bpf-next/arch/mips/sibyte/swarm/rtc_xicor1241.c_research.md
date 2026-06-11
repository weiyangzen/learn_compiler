# Research: sources/bpf-next/arch/mips/sibyte/swarm/rtc_xicor1241.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/sibyte/swarm/rtc_xicor1241.c`
- Purpose/integration: SMBus RTC/NVRAM accessors for Xicor X1241, alternative SWARM persistent-clock backend.
- Key symbols/deps: three-byte address/data protocol in `xicor_read()`/`xicor_write()`, RTC unlock sequence through `X1241REG_SR_WEL`/`RWEL`, time getters/setters, and `xicor_probe()`.
- Risks/study notes: year is split across `YR` and `Y2K`; hour handling preserves 12h vs 24h format. As with the M41T81 driver, most write helpers do not bubble errors up to callers.
