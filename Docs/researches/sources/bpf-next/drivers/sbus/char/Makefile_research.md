# Research: sources/bpf-next/drivers/sbus/char/Makefile

Source group: `group-003165-8ccead43cb97`
Grouped report: `Docs/researches/groups/group-003165-8ccead43cb97_research.md`

## `sources/bpf-next/drivers/sbus/char/Makefile`
- Purpose: object selection for SPARC misc char/platform drivers.
- Important configuration: composite object `bbc-objs := bbc_i2c.o bbc_envctrl.o`; per-config objects map directly from Kconfig options.
- Dependencies: `CONFIG_BBC_I2C` builds `bbc.o` from the two source files above; all others are standalone module/built-in objects.
- Integration role: ties together the BBC I2C core and envctrl helper as a single final object while leaving other drivers separate.
- Risks: object aggregation means symbols shared between `bbc_i2c.c` and `bbc_envctrl.c` are private to that combined module unless exported.
- Study notes: `oradax.o` is built from a single source file despite larger subsystem scope.
