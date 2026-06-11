## `sources/binutils-gdb/gas/config/tc-csky.c`
Purpose: the C-SKY GAS backend implementation. It owns target option parsing, CPU/ISA selection, opcode/macro lookup, operand parsing, literal-pool management, instruction relaxation, relocation emission, ELF attribute tagging, pseudo-op handling, and DWARF/register hooks.

Important symbols/configuration:
- Global target state: `mach_flag`, `arch_flag`, `isa_flag`, `dsp_flag`, `float_abi`, plus many behavior toggles such as `do_pic`, `do_long_jump`, `do_force2bsr`, `do_extend_lrw`, `do_func_dump`, `do_br_dump`, `do_intr_stack`.
- Core tables: `csky_relax_table`, `csky_archs`, `csky_cpus`, `v1_macros_table`, `v2_macros_table`, `md_longopts`, `md_pseudo_table`.
- Central parse/emit state: `struct csky_insn_info csky_insn`, global `error_state`, literal-pool storage `litpool[]`, `poolsize`, `poolspan`, `poolsym`.
- Main GAS hooks: `md_begin`, `md_assemble`, `md_parse_option`, `md_convert_frag`, `md_apply_fix`, `tc_gen_reloc`, `csky_relax_frag`, `md_estimate_size_before_relax`, `csky_md_finish`.
- Key helpers: `parse_cpu`, `parse_arch`, `parse_opcode`, `parse_operands`, `get_operand_value`, `csky_generate_frags`, `csky_generate_insn`, `dump_literals`, `enter_literal`, `check_literals`, `mapping_state`.
- Architecture-specific lowering lives in many worker functions such as `v1_work_lrw`, `v1_work_jbsr`, `v2_work_lrw`, `v2_work_jbsr`, `v2_work_addi`, `v2_work_subi`, `v2_work_jbtf`, `v2_work_jbr`, plus float/DSP workers.

Dependencies:
- GAS core/parser/fragment APIs from `as.h`, `subsegs.h`, `dwarf2dbg.h`, `dw2gencfi.h`, `write.h`-style interfaces via included headers.
- BFD/ELF relocation and object-attribute APIs, especially `bfd_elf_add_obj_attr_*`, `bfd_reloc_type_lookup`, `bfd_set_arch_mach`, `fix_new_exp`.
- C-SKY opcode/register metadata from `opcodes/csky-opc.h`, `opcode/csky.h`, and `elf/csky.h`.
- Target helper functions/macros not defined here, such as `csky_get_general_regno`, `csky_get_control_regno`, `cskyv1_psr_bits`, `csky_v1_opcodes`, `csky_v2_opcodes`.

Integration role:
- This is the machine-dependent layer that binds generic GAS to C-SKY encoding rules.
- It emits ABI-relevant ELF attributes (`Tag_CSKY_*`), mapping symbols `$t`/`$d`, relaxation frags, and target relocations, so it directly affects linker/disassembler/debugger behavior.
- Pseudo-ops are wrapped to keep literal-pool distance accounting correct when data appears in `.text`.

Risks:
- Heavy reliance on mutable global state makes behavior order-sensitive and hard to reason about across nested macro expansion (`csky_macro_md_assemble` re-enters `md_assemble`).
- V1/V2 split is pervasive; many code paths are hand-specialized with different relax lengths and relocation semantics, so regressions can be architecture-specific.
- Relaxation/literal-pool logic is fragile: `poolspan`, alignment padding, inserted branches, and TLS addend bookkeeping must stay consistent with emitted sizes.
- Several paths encode instructions manually instead of through shared table logic, increasing drift risk.
- Visible possible defect: `v2_work_subi` checks `csky_insn.val[2]` in a 2-operand branch, which looks inconsistent with the surrounding `val[1]` usage.

Study notes:
- Best reading path is `md_begin` -> opcode/macro hash setup -> `md_assemble` -> `parse_opcode`/`parse_operands` -> worker or generic emit path -> `check_literals` -> `md_convert_frag`/`md_apply_fix`.
- Literal pools are central to C-SKY immediate handling; track `enter_literal`, `dump_literals`, and `parse_rt`/`parse_rtf` together.
- Relaxation is split by ABI generation: old V1 uses `C(...)` states and custom long-jump synthesis; V2 uses explicit `COND_DISP10`, `JCOND_DISP32`, `LRW_DISP16`, etc.
- `md_pseudo_table` is not just syntax sugar; it preserves pool accounting and section/mapping transitions.

## `sources/binutils-gdb/gas/config/tc-csky.h`
Purpose: target registration header for the C-SKY GAS backend. It wires generic assembler hooks and constants to the `tc-csky.c` implementation.

Important symbols/configuration:
- Target identity: `TARGET_ARCH`, `TARGET_FORMAT`, `LISTING_HEADER`, `TARGET_BYTES_BIG_ENDIAN`.
- Hook bindings: `MD_PCREL_FROM_SECTION`, `TC_GENERIC_RELAX_TABLE`, `md_finish`, `md_relax_frag`, `TC_CONS_FIX_NEW`, `TC_FORCE_RELOCATION`, `tc_fix_adjustable`.
- Literal/relax constants shared with emit logic: `PAD_LITERAL_LENGTH`, `PAD_FILL_CONTENT`.
- DWARF configuration: `DWARF2_LINE_MIN_INSN_LENGTH`, `DWARF2_ADDR_SIZE`, `DWARF2_FDE_RELOC_SIZE`, `DWARF2_DEFAULT_RETURN_COLUMN`, `DWARF2_CIE_DATA_ALIGNMENT`, plus CFI/regname hook macros.
- Segment/fix extensions: `map_state`, `csky_segment_info_type`, `struct tls_addend`, `TC_FIX_TYPE`, `TC_INIT_FIX_DATA`.

Dependencies:
- Includes `write.h` for `relax_typeS` and assembler internals.
- Exposes `tc-csky.c` functions as extern hooks.
- `OBJ_ELF` gates the ELF target format function declaration.

Integration role:
- This header is the contract between GAS’s generic machine-dependent framework and the C-SKY backend.
- It enables segment-local mapping-state tracking and extends fixups with TLS literal-origin metadata via `TC_FIX_TYPE`.

Risks:
- Hardcoded DWARF/address sizes assume 32-bit target objects.
- `TARGET_BYTES_BIG_ENDIAN` defaults to 0 while runtime endianness is switched elsewhere, so consumers must respect the dynamic path in `tc-csky.c`.
- Padding constants must remain synchronized with the literal/relax emission logic in `md_convert_frag`.

Study notes:
- Read this file first to understand which generic GAS extension points the backend actually implements.
- `TC_SEGMENT_INFO_TYPE` and `TC_FIX_TYPE` are the two most important structure customizations; they explain later mapping-symbol and TLS-addend behavior in `tc-csky.c`.
