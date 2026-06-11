# Research: sources/binutils-gdb/gdb/iq2000-tdep.c

Source group: `group-000322-559fcdcbedc1`
Grouped report: `Docs/researches/groups/group-000322-559fcdcbedc1_research.md`

## `sources/binutils-gdb/gdb/iq2000-tdep.c`
- Purpose: IQ2000 architecture backend for GDB: register definitions, pointer/address conversion, prologue analysis, unwinding, breakpoint encoding, ABI return/call conventions, and `gdbarch` registration.
- Important symbols/configuration: register enum (`E_R*`, `E_PC_REGNUM`, `E_SP_REGNUM`, `E_FP_REGNUM`, `E_FN_RETURN_REGNUM`); Harvard address helpers `insn_ptr_from_addr`/`insn_addr_from_ptr`; prologue scanner macros for `ADDIU`, `MOVE`, `STORE WORD`; `iq2000_frame_cache`; return handling via `iq2000_return_value`; call setup via `iq2000_push_dummy_call`.
- Dependencies: built on generic GDB arch/frame infrastructure (`gdbarch`, frame base/unwind APIs, DWARF2 unwinders, regcache, memory access, symtab/line lookup, BFD arch info).
- Integration role: plugs IQ2000-specific semantics into `gdbarch_init`: register set, scalar sizes/formats, prologue skipping, stack frame layout, software breakpoint bytes, dummy calls, and unwinders.
- Risks: prologue analysis is instruction-pattern based and legacy-tolerant; optimized or unusual compiler output can confuse saved-register/frame-size reconstruction. Return-value and argument passing logic encode ABI assumptions that would break if toolchains differ from this model.
- Study notes: `iq2000_scan_prologue` is the critical ABI-recovery routine; `iq2000_pass_8bytetype_by_address` and `iq2000_push_dummy_call` capture most of the calling convention nuance.
