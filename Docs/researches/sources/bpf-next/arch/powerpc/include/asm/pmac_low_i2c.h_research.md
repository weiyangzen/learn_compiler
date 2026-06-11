# Research: sources/bpf-next/arch/powerpc/include/asm/pmac_low_i2c.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/pmac_low_i2c.h`
Purpose: low-level PowerMac I2C bus abstraction for platform code and legacy controller drivers.

Important symbols/configuration: enumerates I2C modes (`dumb`, `std`, `stdsub`, `combined`), address direction bits, bus types (`keywest`, `pmu`, `smu`), and bus feature flags (`pmac_i2c_can_largesub`, `pmac_i2c_multibus`).

Dependencies: opaque `pmac_i2c_bus`, `device_node`, and standard `i2c_adapter`; all real behavior lives in out-of-line implementations declared here.

Integration role: bridges OF device nodes and controller instances, exposes adapter matching helpers for driver discovery, and provides platform-only transaction primitives (`open`, `close`, `setmode`, `xfer`).

Risks: comments indicate legacy locking APIs remain exported for `i2c-keywest`; consumers must respect bus/node semantics for multibus controllers because address extraction strips encoded bus bits.

Study notes: `pmac_i2c_get_dev_addr()` returns the 7-bit address already shifted for direct OR with `pmac_i2c_read`/`write`, which is a subtle API contract.
