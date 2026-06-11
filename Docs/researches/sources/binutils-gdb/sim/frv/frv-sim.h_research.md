# Research: sources/binutils-gdb/sim/frv/frv-sim.h

Source group: `group-000612-4a3475ae4c9b`
Grouped report: `Docs/researches/groups/group-000612-4a3475ae4c9b_research.md`

## `sources/binutils-gdb/sim/frv/frv-sim.h`
This is the central FR-V simulator private header. It defines reset register constants, hardware/register accessor prototypes, interrupt/exception data structures, PSR/ISR/ESR/FSR/MSR/FQ bitfield macros, non-excepting instruction state, cache helpers, memory helper prototypes, and simulator lifecycle/reset APIs.

Important configuration points include `SPR_IS_ACC`, `RSTR_*` reset constants, `frv_interrupt_state`, `previous_vliw_pc`, `frv_current_fm_slot`, and the many field macros like `GET_HSR0_DCE`, `SET_ESR_EC`, `GET_FSR_TEM`, `SET_MSR_MTT`, `GET_NECR_VALID`, etc. The interrupt model is explicit: kinds, classes, exception codes, queue element payloads, timers, and saved write data are all modeled here. Non-excepting instruction support is also first-class via `NESR`, `NEEAR`, and flag helpers.

Dependencies are broad: it assumes CGEN CPU state macros/types, write queue infrastructure, cache machinery, and other FR-V-specific source files implementing the declared functions. Integration role is “shared control plane” for register semantics, interrupt processing, cache control, memory access, profiling, and main-loop writeback. Risks are heavy macro reliance, direct hardware-array mutation (`CPU(h_spr[..])` paths), and machine-specific behavior encoded as bit-twiddling rather than typed helpers. Study note: this header is the best map of simulator state layout and exception side effects.
