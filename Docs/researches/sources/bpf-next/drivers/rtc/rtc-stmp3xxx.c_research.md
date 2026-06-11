# Research: sources/bpf-next/drivers/rtc/rtc-stmp3xxx.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-stmp3xxx.c`
- Purpose/integration: Freescale STMP3xxx/MMIO RTC driver with alarm support and optional child watchdog registration.
- Key symbols/deps: `stmp3xxx_wait_time()` waits until the seconds register is not marked stale, alarm enable toggles both persistent wake bits and IRQ mask bits, and optional `stmp3xxx_wdt_register()` spawns a watchdog child using RTC-domain accessors; depends on `stmp_reset_block`, SoC-specific SET/CLR register semantics, OF, IRQ, RTC core.
- Risks/study notes: reset policy is conditional on watchdog state, and suspend/resume forcibly reset the block then clear alarm-persistent bits; crystal source selection is partly fuse-driven and partly DT-overridable, which affects low-power behavior.
