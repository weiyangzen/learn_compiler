# Research: sources/binutils-gdb/gdb/i386-darwin-nat.c

Source group: `group-000316-3771bd278eed`
Grouped report: `Docs/researches/groups/group-000316-3771bd278eed_research.md`

## `sources/binutils-gdb/gdb/i386-darwin-nat.c`
- Purpose: native Darwin x86/x86_64 backend for live register access, debug register control, OSABI detection on attach, and single-step handling around sigreturn.
- Important symbols: `i386_darwin_nat_target`; `fetch_registers`/`store_registers` branch on 32-bit vs 64-bit thread state flavors; debug-register helpers `i386_darwin_dr_set/get*`; `darwin_check_osabi`; `darwin_set_sstep`.
- ABI/configuration: uses Mach `thread_get_state`/`thread_set_state` with `x86_THREAD_STATE`, `x86_FLOAT_STATE`, and `x86_DEBUG_STATE`; single-step logic patches saved flags in signal-return contexts because normal TF handling would be lost by sigreturn.
- Dependencies/integration: depends on Darwin nat support, x86/AMD64 nat helpers, Mach thread-state structs, i387/FXSAVE conversion, and per-ABI thread-state offset tables from `i386-darwin-tdep.h` / AMD64 equivalents.
- Risks: behavior depends on kernel-provided thread-state flavor unions being consistent; sigreturn detection is instruction-byte and syscall-number based; the file mixes 32-bit and 64-bit paths heavily, so flavor mismatches are a common maintenance hazard.
- Study notes: this file is a good reference for how GDB handles Mach-based targets differently from ptrace-based BSD/Linux targets.
