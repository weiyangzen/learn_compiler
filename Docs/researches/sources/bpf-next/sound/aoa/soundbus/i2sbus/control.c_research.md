# Research: sources/bpf-next/sound/aoa/soundbus/i2sbus/control.c

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/sound/aoa/soundbus/i2sbus/control.c`
Implements low-level enable/disable control for Apple I2S buses. Key symbols are `i2sbus_control_init/destroy`, device add/remove bookkeeping, and operations that enable the bus, cell, and clock either via PMF functions or direct KeyLargo feature-control bits based on bus number. Dependencies are macio/PMAC/KeyLargo headers, PMF helpers, and `i2sbus.h`; integration role is the hardware control backend used by the I2S transport layer. Risks/study notes: fallback to raw FCR bits only covers bus 0/1, PMF function discovery is mandatory for other bus numbers, and comments note missing locking/feature-call abstraction around direct register manipulation.
