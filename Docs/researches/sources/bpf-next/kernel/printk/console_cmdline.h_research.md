# Research: sources/bpf-next/kernel/printk/console_cmdline.h

Source group: `group-003925-f2082893e5d8`
Grouped report: `Docs/researches/groups/group-003925-f2082893e5d8_research.md`

## `sources/bpf-next/kernel/printk/console_cmdline.h`
- Purpose: defines the persisted representation of one parsed console command-line entry.
- `struct console_cmdline` fields capture driver name, numeric index, `DEVNAME:0.0`-style unresolved device name, whether the entry came from the user command line vs platform defaults, driver options, and optional braille options.
- The fixed-size `name[16]` and `devname[32]` buffers make console parsing/storage allocation-free in early boot code.
- `user_specified` is policy-relevant: `printk.c` uses it to prioritize explicit `console=` entries over platform defaults when enabling newly registered consoles.
- Integration role: this struct is the handoff object between early boot parameter parsing (`console_setup()` in `printk.c`) and later driver registration/matching (`try_enable_preferred_console()`).
- Risk/study note: `brl_options` exists only under `CONFIG_A11Y_BRAILLE_CONSOLE`, so users of this struct must compile against matching config guards. This explains the wrapper API in `braille.h`.
