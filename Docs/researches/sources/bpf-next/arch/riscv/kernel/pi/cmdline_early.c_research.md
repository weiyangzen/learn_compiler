# Research: sources/bpf-next/arch/riscv/kernel/pi/cmdline_early.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/pi/cmdline_early.c`
- Purpose: extracts an early command line from `/chosen/bootargs` plus `CONFIG_CMDLINE`, and interprets options affecting paging mode or KASLR.
- Important symbols: `get_early_cmdline()`, `set_satp_mode_from_cmdline()`, `set_nokaslr_from_cmdline()`.
- Dependencies: libfdt, `CONFIG_CMDLINE_{FORCE,EXTEND}`, `SATP_MODE_*` constants.
- Integration role: lets very early boot code choose SATP mode or disable KASLR before the full kernel command line path exists.
- Risks: option parsing is string-substring based; `no4lvl`, `no5lvl`, and `nokaslr` are not tokenized.
- Study notes: `CONFIG_CMDLINE_FALLBACK` behavior is represented by appending built-in cmdline when DT bootargs are absent.
