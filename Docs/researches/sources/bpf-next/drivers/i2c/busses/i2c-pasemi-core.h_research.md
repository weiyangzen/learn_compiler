# Research: sources/bpf-next/drivers/i2c/busses/i2c-pasemi-core.h

Source group: `group-001912-0a9284e75dfa`
Grouped report: `Docs/researches/groups/group-001912-0a9284e75dfa_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-pasemi-core.h`
- Purpose: minimal shared definition file for the PA Semi driver family.
- Key symbols/config: `struct pasemi_smbus` stores device, adapter, MMIO base, clock divider, hardware revision, IRQ usage, and completion; exposes `pasemi_i2c_common_probe()` and `pasemi_irq_handler()`.
- Dependencies/integration/risk: acts as the narrow ABI between common core and bus-specific wrappers. Study note: most controller semantics are intentionally hidden in the core C file; the header mostly formalizes ownership and lifecycle glue.
