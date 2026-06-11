# Research: sources/bpf-next/include/linux/mfd/abx500/ab8500-sysctrl.h

Source group: `group-003773-cd2a25db241a`
Grouped report: `Docs/researches/groups/group-003773-cd2a25db241a_research.md`

## `sources/bpf-next/include/linux/mfd/abx500/ab8500-sysctrl.h`
Purpose: register and helper definitions for AB8500/AB9540 system-control register access.

Important symbols/configuration:
- `ab8500_sysctrl_read()` / `ab8500_sysctrl_write()` are the low-level API when `CONFIG_AB8500_CORE` is enabled.
- `ab8500_sysctrl_set()` and `ab8500_sysctrl_clear()` are inline masked-write helpers.
- Large register/bit catalog covers turn-on status, reset status, watchdog, low-battery, system clocks, SMPS clocks, RF clock buffers, dithering, SWAT, and AB9540-specific SYSCLK12 controls.

Dependencies/integration:
- Depends on `linux/bitops.h` for `BIT()`.
- Intended for low-level power/reset/clock control clients that need direct sysctrl register access.

Risks:
- When `CONFIG_AB8500_CORE` is disabled, read/write stubs return `0`; this is silent success, not `-ENODEV`, so misuse can be masked at build/runtime.
- Register addresses are 16-bit flattened values, not `(bank, reg)` pairs; callers must use the right addressing convention.
- This is a write-sensitive control surface: watchdog, reset, and clock bits are easy to misuse.

Study notes:
- The header is effectively a hardware reference sheet with thin wrappers.
- The `*_MASK`/`*_SHIFT` pairs signal fields that should be composed rather than treated as booleans.
