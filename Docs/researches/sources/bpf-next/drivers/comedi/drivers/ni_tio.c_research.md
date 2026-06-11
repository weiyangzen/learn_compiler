# Research: sources/bpf-next/drivers/comedi/drivers/ni_tio.c

Source group: `group-001211-7228363baf41`
Grouped report: `Docs/researches/groups/group-001211-7228363baf41_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_tio.c`
Purpose: core shared implementation for NI general-purpose counters (GPCT) used by other Comedi drivers, covering register access, mode/clock/gate routing, insn config/read/write, initialization, and device object lifetime. Important symbols: variant-specific source/gate constants, `ni_tio_write/read`, soft-register cache helpers (`ni_tio_set_bits`, `ni_tio_get_soft_copy`), clock/gate translation (`ni_*_clk_src`, `ni_*_set_gate*`, `ni_tio_get_*`), routing APIs, and `ni_gpct_device_construct/destroy`; dependencies are Comedi core types plus driver-supplied `read`/`write` callbacks and route-name macros from included headers.

Integration role: this is the reusable hardware-abstraction layer beneath NI board drivers, translating generic `INSN_CONFIG_*` and routing requests into STC/TIO register writes while maintaining a per-chip software mirror protected by `regs_lock`. Risks/study notes: behavior diverges heavily by `ni_gpct_variant`; some m-series gate2/source-subselect paths are explicitly undocumented/FIXME, several operations trust cached register state, counter writes on channel 0 are noted unsafe while armed, and routing APIs only expose gate/A/B/Z selectors, not full source-clock routing.
