# Research: sources/bpf-next/include/dt-bindings/i3c/i3c.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/i3c/i3c.h`
Purpose: small bitfield set for I3C-related I2C timing/filter config; symbols: `I2C_FM`, `I2C_FM_PLUS`, and filter selection bits in positions 4 and 5; deps: none; role: DT encoding for controllers that need these mode flags; risk/study note: some modes are zero-valued defaults, so absence of bits is semantically meaningful.
