# Research: sources/bpf-next/arch/x86/kernel/io_delay.c

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/io_delay.c`
- Purpose: runtime selection of legacy I/O delay strategy used by `inb_p`/`outb_p` style delays.
- Important configuration: delay types `0x80`, `0xed`, `udelay`, `none`; compile-time default from `CONFIG_IO_DELAY_*`; runtime override via `early_param("io_delay", ...)`; DMI quirk table that switches certain HP/Quanta systems from `0x80` to `0xed`.
- Core function: `native_io_delay()` emits the selected delay mechanism and is exported for paravirt/native users.
- Integration role: very small arch utility that compensates for hardware where port `0x80` is unsafe or unnecessary.
- Study note: `udelay(2)` is explicitly only an approximation of old bus-based outb delay semantics.
