# Research: sources/bpf-next/drivers/gpu/drm/radeon/smu7_discrete.h

Source group: `group-001798-459c34d4996e`
Grouped report: `Docs/researches/groups/group-001798-459c34d4996e_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/smu7_discrete.h`
- Purpose: packed SMU7 DPM/thermal/voltage/fan/fuse table layout for discrete GPUs.
- Important symbols: `SMU7_SoftRegisters`; per-domain level structs like `SMU7_Discrete_GraphicsLevel`, `MemoryLevel`, `LinkLevel`, `UvdLevel`; master table `SMU7_Discrete_DpmTable`; MC register/timing tables; `SMU7_Discrete_PmFuses`.
- Dependencies: includes `smu7.h` and relies heavily on external `SMU__NUM_*` dimensions for array sizes and table shape.
- Integration role: this is the host-to-firmware binary contract for discrete-powerplay setup, covering clocks, voltages, throttling intervals, BAPM/DTE thermal coefficients, and memory controller programming.
- Risks: many count fields must stay consistent with fixed-size arrays; comments show omitted/disabled fields, so consumers must match this exact revision; any firmware/header mismatch breaks parsing silently at runtime.
- Study notes: the table is organized by resource domain first, then global policy/timers; `StateInfo` is a compact derived-state view, while `DpmTable` holds the full policy database.
