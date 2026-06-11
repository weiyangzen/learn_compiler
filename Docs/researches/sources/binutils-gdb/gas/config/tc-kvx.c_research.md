# Research: sources/binutils-gdb/gas/config/tc-kvx.c

Source group: `group-000185-b03b2e8a6237`
Grouped report: `Docs/researches/groups/group-000185-b03b2e8a6237_research.md`

## `sources/binutils-gdb/gas/config/tc-kvx.c`
- Purpose: full custom GAS backend for KVX, covering parsing/tokenization integration, bundling, execution-unit/resource checks, multi-word immediate extension handling, pseudo-relocations, ELF/CFI support, function metadata directives, and custom relocation/fixup emission.
- Important symbols/configuration:
  - Global `env` holds target params/options (`abi`, `osabi`, `core`, PIC flags, `arch_size`, diagnostics/resource-check switches, etc.).
  - `kvxinsn` represents one assembled instruction plus extra IMMX words and up to two fixups.
  - Global bundle state: `insbuf`, `immxbuf`, `insncnt`, `immxcnt`, `inside_bundle`, `label_fixes`.
  - `PARALLEL_BIT` marks non-final syllables in a bundle.
- Key subsystems:
  - Option handling: `--march`, PIC/no-PIC, `--check-resources`, `--generate-illegal-code`, `--dump-table`, `--dump-insn`, `--m32`, diagnostics switches, all update `env`.
  - Assembly pipeline: `assemble_tokens` selects opcode formats from `env.opcode_hash`; `insert_operand` resolves registers/modifiers/immediates and builds reloc/IMMX records; `assemble_insn` populates words and IMMX separation; `emit_insn` writes binary words and creates fixups.
  - Bundling: `kvxinsn_compare`, `kvx_reorder_bundle`, `kvx_check_resource_usage`, and `md_assemble` cooperate to validate bundle composition, assign execution units, sort syllables, and emit IMMX in tag order.
  - Parsing hooks: `md_operand` parses `@pseudo(...)` relocation functions into `O_pseudo_fixup`; `kvx_md_start_line_hook` rewrites `;;` bundle terminators into a synthetic `BE` opcode and rejects malformed bundle-stop syntax.
  - Relocations/fixups: `md_apply_fix`, `kvx_cons_fix_new`, `tc_gen_reloc`, `kvx_force_reloc`, `kvx_force_reloc_sub_same`, `kvx_validate_sub_fix`, `kvx_handle_align`.
  - ELF/debug support: `.proc`/`.endp`/`.type`, automatic function size/type marking, DWARF CFA defaults, register-to-DWARF mapping.
- Dependencies: heavy dependence on KVX opcode/core tables from `opcode/kvx.h`, BFD relocation/howto APIs, ELF KVX definitions, GAS frag/fix/symbol infrastructure, custom parser helpers declared in `tc-kvx.h`.
- Integration role: this is a largely standalone assembler frontend/backend inside GAS, with far more target-owned logic than CGEN-based ports. It owns syntax normalization, instruction scheduling constraints, relocation formation, and bundle semantics.
- Risks:
  - Many hard failures (`as_fatal`) on malformed bundles, unsupported relocations, resource overuse, or internal assumptions.
  - Global mutable state (`inside_bundle`, `last_proc_sym`, `immxcnt`, label postponement) makes control flow sensitive to parse order.
  - Bundling/resource logic is partly described as “hack” and assumes bundling classes are currently identical across cores.
  - `md_apply_fix` only handles a subset of relocation types directly and fatals on unsupported ones.
- Study notes: start with `md_begin`, then `md_assemble`, then the bundling helpers. `insert_operand` and `md_apply_fix` are the highest-value places for understanding relocation encoding and IMMX splitting.
