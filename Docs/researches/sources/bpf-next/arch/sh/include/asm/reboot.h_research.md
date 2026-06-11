# Research: sources/bpf-next/arch/sh/include/asm/reboot.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/reboot.h`
- Purpose/key symbols: Machine reboot/poweroff abstraction via `machine_ops`, plus native crash-shutdown declaration.
- Dependencies/integration/risks: Platform shutdown paths dispatch through this global ops table. Risk is board code must populate all relevant hooks.
