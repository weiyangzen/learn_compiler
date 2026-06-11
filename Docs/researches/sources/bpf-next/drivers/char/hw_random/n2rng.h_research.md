# Research: sources/bpf-next/drivers/char/hw_random/n2rng.h

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/n2rng.h`
Private ABI/header for the Niagara2 RNG driver: it defines v1/v2 control-register bitfields, hypervisor fast-call entry points, hypervisor state constants, self-test constants, and the driver’s in-memory state structs (`n2rng_template`, `n2rng_unit`, `n2rng`). Integration-wise it is the boundary between `n2-drv.c` and platform/hypervisor details, especially chip-version-specific field shifts and the `sun4v_rng_*` call signatures. Study notes: this file encodes most hardware/HV assumptions, including default accumulation/watchdog values and limits (`N2RNG_BLOCK_LIMIT`, `N2RNG_BUSY_LIMIT`, `N2RNG_HCHECK_LIMIT`), so changes here directly affect timeout/retry behavior.
