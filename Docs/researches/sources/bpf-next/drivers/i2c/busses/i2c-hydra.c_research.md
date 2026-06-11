# Research: sources/bpf-next/drivers/i2c/busses/i2c-hydra.c

Source group: `group-001909-fc7cf3d159e6`
Grouped report: `Docs/researches/groups/group-001909-fc7cf3d159e6_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-hydra.c`
- Purpose: minimal Apple Hydra PCI bit-banged I2C adapter using `CachePD` GPIO-like bits in Hydra Mac I/O.
- Key symbols: static `hydra_bit_data` supplies `setsda/setscl/getsda/getscl` callbacks over `CachePD`; static `hydra_adap` is the only adapter instance.
- Flow/dependencies: PCI probe reserves a 4-byte subregion around `CachePD`, maps BAR0, clears output-enable bits, then registers the bus with `i2c_bit_add_bus()`; depends on `asm/hydra.h`, PCI resource helpers, and `i2c-algo-bit`.
- Risks/study notes: driver is singleton-style with global adapter/bit_data, so multi-device scaling is not designed for; open-drain behavior is emulated by toggling OE bits rather than output values; there is no locking beyond what `i2c-algo-bit`/adapter core provides.
