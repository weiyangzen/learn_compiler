# Research: sources/binutils-gdb/sim/bfin/dv-bfin_cec.c

Source group: `group-000595-f25bb8eb84f5`
Grouped report: `Docs/researches/groups/group-000595-f25bb8eb84f5_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_cec.c`
Purpose: model of the Core Event Controller. It exposes CEC MMRs, receives hardware port interrupts, manages latching/masking/nesting, handles supervisor transitions, and bridges simulator exceptions/signals to Blackfin event flow.

Important symbols/configuration: `struct bfin_cec` MMR layout, MMR I/O callbacks, port table `bfin_cec_ports`, `_cec_raise`, `cec_exception`, `cec_cli`, `cec_sti`, `cec_return`, `cec_latch`, `cec_hwerr`, and RETI push/pop helpers. `EVT_OVERRIDE`, `IMASK`, `IPEND`, `ILAT`, `IPRIO` are modeled directly.

Dependencies: simulator halt/restart/signals, `devices.h` utilities, event-vector lookup via `dv-bfin_evt.h`, MMU fault logging, and CPU architectural registers/macros from `bfin-sim.h`.

Integration role: central control-plane for faults, traps, interrupts, and privilege changes. Instruction emulation calls into it for `RTI`/`RAISE`/`EXCPT`/supervisor checks; devices signal it through HW ports.

Risks: comments mark several places as approximate, especially service vs error exception return PC, double-fault details, nested return semantics, and non-operating-environment shortcuts. Internal logic around `IPEND[4]`/global masking is subtle and worth regression tests.

Study notes: start with `_cec_raise` and `cec_return`; together they explain entry/exit state transitions, stack-pointer alias swapping, loop-bottom LSB protection, and global interrupt masking.
