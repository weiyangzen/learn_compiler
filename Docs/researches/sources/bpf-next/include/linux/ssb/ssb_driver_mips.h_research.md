# Research: sources/bpf-next/include/linux/ssb/ssb_driver_mips.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/ssb/ssb_driver_mips.h`
- Purpose / key symbols / deps: SSB MIPS core support definitions. Declares serial-flash/parallel-flash descriptors, serial-port description, `ssb_mipscore`, and init/clock/IRQ helpers when `CONFIG_SSB_DRIVER_MIPS` is enabled; otherwise stubs.
- Integration / risks / study notes: this is the MIPS-host side of board bring-up, exposing firmware/flash topology and UART information. Risk is that most behavior disappears behind stubs when the config is off, so generic users must not assume presence.
