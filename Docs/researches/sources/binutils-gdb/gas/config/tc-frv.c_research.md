# Research: sources/binutils-gdb/gas/config/tc-frv.c

Source group: `group-000180-4fc1be20d1b3`
Grouped report: `Docs/researches/groups/group-000180-4fc1be20d1b3_research.md`

## `sources/binutils-gdb/gas/config/tc-frv.c`
- Purpose: CGEN-based FR-V assembler with extensive CPU/ABI flag handling, VLIW packing validation, Tomcat-specific nop workarounds, PIC/FDPIC support, and relocation auditing.
- Important symbols/config: `frv_flags`, `frv_mach`, `fr400_audio`, `frv_pic_p`, `frv_pic_flag`, `g_switch_value`, Tomcat debug/stats counters, `FRV_VLIW vliw`, VLIW tracking lists/chains, and pseudo-ops `.eflags`, `.word`, `.picptr`.
- Dependencies/integration: depends on FRV CGEN tables, ELF FRV flags/relocs, `dwarf2_emit_label`, GP-size handling, and many GAS post-pass hooks (`md_cleanup`, `tc_frob_file`, label hooks, custom fixup recording).
- Core behavior: `md_parse_option` drives ELF feature flags and machine selection. `md_assemble` validates target support and VLIW packing via `frv_vliw_add_insn`, adds FR550 accumulator-range checks, and records Tomcat branch/label/nop structure. `frv_tomcat_workaround` later rewrites the VLIW chain to keep only required inserted nop frags. PIC logic includes `frv_pic_ptr`, `frv_force_relocation`, `md_apply_fix` handling for HI/LO/GP/GOT/TLS/function-descriptor relocs, and `frv_frob_file` scanning sections for relocations unsafe under PIC.
- Risks/study notes: this is one of the most stateful backends in the set; Tomcat handling mutates previously emitted frag structure after assembly; PIC correctness depends on a late whole-file relocation audit; multiple ABI/CPU modes share one path, so option interactions matter.
