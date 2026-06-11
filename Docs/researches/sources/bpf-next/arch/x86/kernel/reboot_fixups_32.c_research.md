# Research: sources/bpf-next/arch/x86/kernel/reboot_fixups_32.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/reboot_fixups_32.c`
- Purpose: 32-bit board/chipset-specific reboot fixups invoked before generic reboot methods.
- Important symbols/config: `mach_reboot_fixups()`, fixup callbacks for `cs5530a`, `cs5536`, `rdc321x`, `ce4100`, and the `fixups_table[]`.
- Dependencies/integration: probes PCI devices and performs direct config/MSR/port writes intended to trigger immediate reset.
- Risks: these are hardware-specific escape hatches and assume direct PCI access is safe; the code bails out in interrupt context to avoid unsafe PCI probing.
- Study notes: this file is only consulted from reboot flow; if a fixup succeeds, control is expected not to return.
