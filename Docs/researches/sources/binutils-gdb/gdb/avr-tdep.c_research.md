# Research: sources/binutils-gdb/gdb/avr-tdep.c

Source group: `group-000283-af2011777a3b`
Grouped report: `Docs/researches/groups/group-000283-af2011777a3b_research.md`

## `sources/binutils-gdb/gdb/avr-tdep.c`
- Purpose: full AVR architecture support: address-space modeling, register typing, prologue analysis, frame unwinding, calling convention, dummy calls, breakpoint encoding, DWARF register mapping, and an AVR-specific info command.
- Important symbols/configuration: register numbers/constants (`AVR_*`), memory-space markers (`AVR_IMEM_START`, `AVR_SMEM_START`, `AVR_MEM_MASK`), `avr_unwind_cache`, `avr_gdbarch_tdep`, address conversion helpers, `avr_scan_prologue`, frame callbacks, `avr_push_dummy_call`, address-class mapping for `flash`, and `avr_gdbarch_init`.
- Dependencies: broad `gdbarch` hooks, frame/unwind infrastructure, register cache, symbol lookup, remote target object reads (`TARGET_OBJECT_AVR`), builtin type creation, and BFD machine IDs to determine `call_length`.
- Integration role: `avr_gdbarch_init` installs nearly all AVR-specific behavior into `gdbarch`. The prologue scanner feeds both `skip_prologue` and frame unwinding. `avr_io_reg_read_command` is an extension command layered atop a remote target protocol convention.
- Risks: AVR has nonstandard address semantics and mixed units; code/program pointers differ from data pointers, and stack-return PCs are stored big-endian while most architecture state is little-endian. Prologue scanning is pattern-based and device/compiler-option sensitive (`-mcall-prologues`, interrupt/signal forms, `sbiw` absence), so new compiler output can break unwinding or prologue skipping. Memory-space masks are documented as compromised for large programs due to historical address-space conflicts.
- Study notes: this file is dense but organized around architecture responsibilities. Start with `avr_gdbarch_init`, then read the address conversion functions, `avr_scan_prologue`, frame unwind path, and finally dummy-call/return-value conventions.
