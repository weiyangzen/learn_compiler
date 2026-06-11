# Research: sources/bpf-next/arch/powerpc/sysdev/rtc_cmos_setup.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/rtc_cmos_setup.c`
- Purpose: register a `rtc_cmos` platform device from OF-described PC-style RTC hardware.
- Key symbols/config: `add_rtc()` `fs_initcall`, compatible-node probes for `"pnpPNP,b00"`, `"chrp,iic"`, and `"pnpPNP,000"`, plus the hard check that DT IO base matches `RTC_PORT(0)`.
- Dependencies/integration/risks: tightly tied to i8259-style IRQ numbering (`8`) and hardcoded CMOS IO layout; if DT deviates from those assumptions, init aborts.
