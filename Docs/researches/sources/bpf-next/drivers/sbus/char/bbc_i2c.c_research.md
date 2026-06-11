# Research: sources/bpf-next/drivers/sbus/char/bbc_i2c.c

Source group: `group-003165-8ccead43cb97`
Grouped report: `Docs/researches/groups/group-003165-8ccead43cb97_research.md`

## `sources/bpf-next/drivers/sbus/char/bbc_i2c.c`
- Purpose: low-level BBC I2C controller driver for UltraSPARC-III platforms, plus bus/device attachment helpers consumed by the BBC envctrl code.
- Important symbols: PCF-like control/status bit definitions, `bbc_i2c_attach/detach`, byte/buffer read/write helpers, `wait_for_pin()`, IRQ handler, `attach_one_i2c()`, and `bbc_i2c_probe()/remove()`.
- Dependencies: platform OF resources, raw MMIO via `readb/writeb`, IRQ delivery, `bbc_envctrl_init()/cleanup()`, and internal `bbc_i2c_bus`/`bbc_i2c_client` structures from the local header.
- Integration role: platform driver exposing a proprietary blocking I2C access API rather than Linux’s generic I2C subsystem; initializes child-device table and hands the bus to envctrl.
- Risks: comments note this should eventually use the i2c bus layer; blocking polling/interrupt hybrid with repeated 250ms waits can stall callers; cleanup paths and probe error paths have resource-order sensitivity; the `set_device_claimage` name suggests old code and deserves careful review, though behavior is simple.
- Study notes: `bbc_i2c_getdev()` iterates a fixed `NUM_CHILDREN` array populated from OF child nodes, not dynamic enumeration.
