# Research: sources/bpf-next/arch/sh/include/cpu-sh3/cpu/gpio.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/cpu-sh3/cpu/gpio.h`
- Purpose/key symbols: SH-3 GPIO/pin-function register address definitions for SH7720/7721 and SH7709 families.
- Dependencies/integration/risks: Lower-level than the enum pinmux headers: these are actual control/data register addresses. Risk is datasheet discrepancies noted in comments.
