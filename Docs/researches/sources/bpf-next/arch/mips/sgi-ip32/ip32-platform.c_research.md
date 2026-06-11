# Research: sources/bpf-next/arch/mips/sgi-ip32/ip32-platform.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip32/ip32-platform.c`
- Purpose: platform-device registration for serial, Ethernet, audio, buttons, and RTC on IP32.
- Key symbols: `uart8250_device`, `meth_devinit()`, `sgio2audio_devinit()`, `sgio2btns_devinit()`, `ip32_rtc_device`, `sgio2_rtc_devinit()`.
- Dependencies/integration: serial ports are exposed as 8250 devices with padded register spacing, the RTC is configured with `ds1685_rtc_platform_data` including `plat_prepare_poweroff = ip32_prepare_poweroff`, and simple platform devices cover the rest.
- Risks/study notes: device creation is straightforward and mostly uses simple alloc/register patterns. The RTC `regstep = 0x100` is a key hardware quirk.
