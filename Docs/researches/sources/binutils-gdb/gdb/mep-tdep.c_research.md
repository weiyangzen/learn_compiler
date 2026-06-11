# Research: sources/binutils-gdb/gdb/mep-tdep.c

Source group: `group-000329-ae5bd5ed3884`
Grouped report: `Docs/researches/groups/group-000329-ae5bd5ed3884_research.md`

## `sources/binutils-gdb/gdb/mep-tdep.c`
- Purpose: MeP target-dependent `gdbarch` implementation for GDB. It defines register layout, pseudo-register behavior, disassembly hookup, prologue analysis, frame unwinding, return-value ABI, dummy calls, and architecture initialization for Toshiba MeP’s configurable core/coprocessor model.
- Important symbols/config: `mep_gdbarch_tdep` stores `cpu_desc` and ELF-selected `me_module`; `mep_config_map`/CGEN tables drive module-specific register naming and capabilities; large `enum` fixes raw/pseudo register numbers as protocol ABI; `mep_csr_registers` defines writable CSR bitmasks; `MEP_OPT_*` mirrors `$OPT` bits.
- Dependencies: heavy on GDB arch/frame/regcache APIs plus CGEN/libopcodes (`mep-desc.h`, `mep-opc.h`, `cgen/bitset.h`) and ELF MeP flags (`elf/mep.h`). Uses live target registers when available and falls back to ELF-selected module state otherwise.
- Integration role: registered via `INIT_GDB_FILE (mep_tdep)` and `gdbarch_register (bfd_arch_mep, mep_gdbarch_init)`. It is the binding layer between generic GDB mechanisms and MeP-specific ABI/instruction semantics.
- Risks: dynamic register visibility depends on current module/options, so behavior changes between file-only and live-target contexts; prologue analysis is intentionally conservative and stops on unknown instructions/VLIW ambiguity; `opt_from_option_mask` visibly duplicates the DIV mapping entry, which is harmless if redundant but worth checking; raw-to-pseudo mapping for coprocessor regs always prefers 64-bit pseudo regs, which is deliberate but subtle.
- Study notes: the core flow is `current_me_module/current_options` -> register-name/type decisions -> pseudo register read/write -> `mep_get_insn` + `mep_analyze_prologue` -> frame unwinder. This file is the main reference for MeP ABI assumptions inside GDB.
