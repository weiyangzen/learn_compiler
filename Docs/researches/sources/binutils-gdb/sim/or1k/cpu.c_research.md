# Research: sources/binutils-gdb/sim/or1k/cpu.c

Source group: `group-000631-d60dfeaf2965`
Grouped report: `Docs/researches/groups/group-000631-d60dfeaf2965_research.md`

## `sources/binutils-gdb/sim/or1k/cpu.c`

Machine-generated CGEN support layer for the `or1k32bf` simulator CPU model. The file is almost entirely a typed accessor surface: each `or1k32bf_h_*_get`/`_set` function reads or writes one architectural state field, exposing the simulated CPU/register file through stable C functions instead of direct macro use.

Important symbols and configuration visible here:
- `#define WANT_CPU or1k32bf` and `#define WANT_CPU_OR1K32BF` select the target CPU specialization before including simulator headers.
- `sim-main.h` and `cgen-ops.h` provide the simulator types/macros used throughout: `SIM_CPU`, integer/FP typedefs (`USI`, `SI`, `DI`, `SF`, `DF`, `BI`), `GET_H_*`, `SET_H_*`, and `CPU(...)`.
- Major accessor groups:
  - Core execution state: `or1k32bf_h_pc_get/set`, `h_gpr`, `h_spr`.
  - FP and wide registers: `h_fsr`, `h_fd32r`, `h_i64r`.
  - System registers: `h_sys_vr`, `upr`, `cpucfgr`, `npc`, `sr`, `ppc`, `fpcsr`, `epcr*`, `eear*`, `esr*`, `coreid`, `numcores`, huge `h_sys_gpr0..511`.
  - Peripheral/special state: MAC (`h_mac_maclo/machi`), tick timer (`h_tick_ttmr`).
  - Decoded bitfield-style views into larger system registers: `h_sys_vr_rev/cfg/ver`, `h_sys_upr_*`, `h_sys_cpucfgr_*`, `h_sys_sr_*`, `h_sys_fpcsr_*`.
  - Simulator-private state not routed through `GET_H_*`: `h_atomic_reserve`, `h_atomic_address`, `h_roff1`, accessed directly with `CPU(...)`.

Integration role:
- This is ABI glue between the generated ISA description and the rest of the GNU simulator. Instruction semantics, debugger hooks, and generic CGEN machinery can call these uniform accessor functions without hardcoding struct layout.
- The typed bitfield accessors suggest other parts of the simulator can manipulate decoded feature/status bits as first-class operands, not only raw whole-register values.

Risks and caveats:
- No validation is visible: indexed accessors like `h_spr`, `h_gpr`, `h_fsr`, `h_fd32r`, `h_i64r` trust `regno`; safety depends on the backing macros.
- The enormous accessor inventory is repetitive and generated; manual edits would be fragile and likely overwritten.
- `current_cpu` is often only meaningful through macros; if macro expansion changes, these wrappers inherit that behavior silently.
- The `h_sys_gpr0..511` bank implies a very large synthetic/system register namespace; misuse elsewhere could be hard to audit because this layer is mechanically uniform.

Study notes:
- Treat this file as a register/state map, not behavioral logic.
- To understand actual storage, look upstream to the definitions of `GET_H_*`, `SET_H_*`, and the `SIM_CPU`/`CPU(...)` layout in the included headers.
- To understand why these specific registers and bitfields exist, the corresponding CGEN machine description is the real source of truth; this file is the emitted accessor layer.
