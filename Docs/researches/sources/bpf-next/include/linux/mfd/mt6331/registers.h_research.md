# Research: sources/bpf-next/include/linux/mfd/mt6331/registers.h

Source group: `group-003777-ce305b348a80`
Grouped report: `Docs/researches/groups/group-003777-ce305b348a80_research.md`

## `sources/bpf-next/include/linux/mfd/mt6331/registers.h`
- Purpose: complete register map for the MT6331 PMIC.
- Important symbols: startup/top/clock/reset/interrupt/dew registers, large buck families (`VDVFS11-14`, `VGPU`, `VCORE1/2`, `VIO18`), isink/analdo/sysldo/digldo, OTP, RTC mix, audio codec/PLL/bias blocks, AUXADC, and accessory detect.
- Dependencies/integration: used as the raw offset layer beneath regmap-driven subsystem drivers.
- Risks: addresses are dense and mostly comment-free beyond block names; correctness depends on downstream code using the right block/register family.
- Study notes: compared with MT6328, this chip exposes more DVFS-specific buck blocks and a richer audio analog register area.
