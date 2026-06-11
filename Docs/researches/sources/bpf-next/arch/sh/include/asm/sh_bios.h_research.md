# Research: sources/bpf-next/arch/sh/include/asm/sh_bios.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/sh_bios.h`
- Purpose/key symbols: Optional LinuxSH standard BIOS interface. Under `CONFIG_SH_STANDARD_BIOS`, exposes console, GDB detach, node address, shutdown, and VBR init/reload; otherwise only VBR helpers become no-ops.
- Dependencies/integration/risks: Boot/debug paths can depend on this firmware layer. Risk is compile-time disappearance of most BIOS helpers when the config is off.
