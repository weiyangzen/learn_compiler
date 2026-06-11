# Research: sources/binutils-gdb/gas/testsuite/gas/i386/relax-5.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/relax-5.s`
Checks calls from `.init.text` to `printk@PLT` and plain `printk`, with the callee later defined in `.text`; configuration is section switching between init and normal text; role is section-aware call relaxation and PLT relocation selection; risk is special handling of init sections.
