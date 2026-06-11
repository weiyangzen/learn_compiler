# Research: sources/bpf-next/arch/arm/mach-s3c/pm-gpio.c

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/pm-gpio.c`
- Purpose: suspend/resume preservation for Samsung GPIO banks with 1-bit, 2-bit, and S3C64XX-only 4-bit configuration models; exports `samsung_gpio_pm_{1bit,2bit,4bit}` and global save/restore walkers.
- Dependencies/integration: works with `struct samsung_gpio_chip`, per-chip `pm` ops, and global chip discovery via `samsung_gpiolib_getchip()`. Risks: resume logic is carefully ordered to avoid pin glitches; any bank model mismatch or incorrect `ngpio`/base layout corrupts restoration.
