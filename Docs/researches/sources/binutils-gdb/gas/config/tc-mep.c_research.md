# Research: sources/binutils-gdb/gas/config/tc-mep.c

Source group: `group-000188-d78ae39e4a77`
Grouped report: `Docs/researches/groups/group-000188-d78ae39e4a77_research.md`

## `sources/binutils-gdb/gas/config/tc-mep.c`

- Purpose: GAS backend for Toshiba MeP. It owns option parsing, instruction assembly, VLIW/core mode handling, relaxation, relocation selection/application, ELF section flag handling, and final fixup ordering.
- Important state and symbols:
  - `mep_insn` captures a parsed instruction plus CGEN fields, emitted bytes, saved fixups, and operand indices for deferred VLIW handling.
  - Global mode/config state: `mode` (`CORE`/`VLIW`), `pluspresent`, `allow_disabled_registers`, `library_flag`, `mep_cop`, `optbits`, `optbitset`.
  - Pseudo-ops: `.vliw`, `.core`, `.vtext`, `.noregerr`, plus `.word`.
  - Command-line switches map to per-feature opcode enable bits and endian/config selection via `md_parse_option`.
- Dependencies:
  - Heavy integration with GAS CGEN helpers (`gas_cgen_*`, `cgen_*`) for parse/encode/fixup pipelines.
  - ELF/BFD hooks drive arch/mach selection, private flags, section flags, reloc emission, and relaxation (`bfd_set_private_flags`, `bfd_default_set_arch_mach`, `gas_cgen_record_fixup`, `fixS`, `fragS`).
  - MeP ISA/config metadata comes from `opcodes/mep-desc.h`, `opcodes/mep-opc.h`, and `elf/mep.h`.
- Integration role:
  - `md_begin` initializes CPU description, parse callback, machine/endian choice, and output ELF flags.
  - `md_assemble` is the main dispatcher: core mode emits one instruction immediately; VLIW mode queues instructions, validates bundle legality, inserts matching NOPs when required, then flushes via `mep_process_saved_insns`.
  - Relaxation support is target-specific: `md_relax_table`, `subtype_mappings`, `md_estimate_size_before_relax`, `mep_relax_frag`, and `md_convert_frag` rewrite short branches into longer forms or synthetic multi-insn forms.
  - Relocation hooks (`md_cgen_lookup_reloc`, `mep_apply_fix`, `md_pcrel_from_section`, `mep_frob_file`, `mep_force_relocation`) adapt CGEN/GAS generic behavior to MeP ABI requirements.
- Notable behavior:
  - `mep_parse_operand` intentionally rejects `$foo`-style literals so misspelled registers do not silently become symbols.
  - `mep_check_for_disabled_registers` decodes emitted instruction bits to reject use of special registers gated by optional MUL/DIV, COP, or DEBUG features.
  - `mep_frob_file` reorders unmatched HI16 fixups to immediately precede the matching LO16 fixup, which is required for MeP linker carry handling.
  - IVC2 coprocessor bundling has its own packing path (`mep_check_ivc2_scheduling`) and writes packed slot bits manually into the frag buffer.
- Risks:
  - A large amount of scheduling/packing logic depends on raw bit patterns, instruction lengths, and hard-coded opcode names (`nop`, `cpnop16`, `cpnop32`, `cpnop48`); changes in opcode tables can break bundling subtly.
  - Several fatal paths indicate assumptions rather than recovery, especially around unsupported internally parallel bundles and nonexistent NOP combinations.
  - Relaxation rewrites mutate opcode bytes directly and switch operand reloc types conditionally; this is fragile around endianness and pseudo-64-bit branch forms.
- Study notes:
  - Read in order: `md_begin` -> `md_assemble` -> `mep_process_saved_insns` -> scheduling helpers -> relaxation functions -> relocation hooks.
  - The main conceptual split is “CGEN handles individual insns” while this file handles MeP-specific bundle legality, relaxation policy, and ELF relocation semantics.
