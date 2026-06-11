# Research: sources/binutils-gdb/sim/cris/cpuv32.h

Source group: `group-000604-2726ca384387`
Grouped report: `Docs/researches/groups/group-000604-2726ca384387_research.md`

## `sources/binutils-gdb/sim/cris/cpuv32.h`
Machine-generated CGEN CPU-family header for the CRIS v32 simulator backend. It defines the concrete CPU state layout, register access macros, semantic argument buffers, and instruction-field extraction helpers that the generated decoder/semantic engine uses.

Important symbols and configuration:
- `CRISV32F_CPU_DATA` holds architectural state under `hardware`: `h_pc`, `h_gr_acr[16]`, `h_sr_v32[16]`, condition bits (`h_cbit`, `h_vbit`, `h_zbit`, `h_nbit`, `h_xbit`), mode/interrupt bits (`h_ubit_v32`, `h_ibit_v32`, `h_mbit`, `h_qbit`, `h_sbit`), and saved kernel stack state.
- `GET_H_*` / `SET_H_*` macros encode architectural behavior, not just raw storage. Examples: `SET_H_PC` clears bit 0, `SET_H_SR_V32` special-cases writable/read-only SRs, `SET_H_UBIT_V32` swaps stack pointers on entry to user mode, and `SET_H_IBIT_V32` / `SET_H_MBIT` / `SET_H_SBIT` call simulator hooks when enabling features.
- Virtual register aliases (`GET_H_SR`, `GET_H_SUPR`, `GET_H_PREFIXREG_V32`, etc.) present a uniform CGEN-facing interface. Some “move” pseudo-registers are deliberately unsupported and trigger `cgen_rtx_error`.
- `MODEL_CRISV32_DATA` stores pipeline hazard history for the v32 timing model.
- `union sem_fields`, `struct argbuf`, and `struct scache` define the per-instruction decoded operand/state payload passed into semantic handlers.
- `EXTRACT_IFMT_*` macros decode instruction fields and extension words directly from memory using CGEN helpers like `EXTRACT_LSB0_UINT` and `GETIMEMUSI`.

Dependencies:
- Depends on CGEN runtime/types from `cgen-engine.h` and macros/functions such as `CPU(...)`, `ANDSI`, `ZEXTBISI`, `GETIMEMUSI`, `cgen_rtx_error`.
- Calls CRIS-specific hooks declared elsewhere: `crisv32f_write_pid_handler`, `crisv32f_usermode_enabled`, `crisv32f_interrupts_enabled`, `crisv32f_nmi_enabled`, `crisv32f_single_step_enabled`, `crisv32f_read_supr`, `crisv32f_write_supr`.

Integration role:
- This is the core ABI between generated decode/execute code and the hand-written simulator support. All CRIS v32 instruction semantics, tracing, register access, and timing hooks rely on these macros and field layouts matching the CGEN description exactly.

Risks:
- Heavy macro logic means side effects are easy to miss; setters often do privilege checks, state migration, or hook calls.
- `SET_H_SR_V32` has dense special handling for privileged SRs and CCS bit packing; mistakes here would corrupt exception/interrupt behavior.
- Many extraction macros directly assume trailing words are present and correctly aligned in simulated memory.
- Unsupported virtual registers and support-register access fail at runtime, not compile time.

Study notes:
- Read this as generated architectural contract rather than hand-maintained logic.
- For behavior, focus first on `SET_H_SR_V32`, `SET_H_UBIT_V32`, `SET_H_IBIT_V32`, and `MODEL_CRISV32_DATA`; they explain most privileged-state and timing interactions.
- The `sfmt_*` entries reveal which semantic handlers care about explicit in/out register dependencies for hazard modeling.
