# Research: sources/binutils-gdb/gas/config/tc-mcore.c

Source group: `group-000187-0d209a20bbb3`
Grouped report: `Docs/researches/groups/group-000187-0d209a20bbb3_research.md`

## `sources/binutils-gdb/gas/config/tc-mcore.c`
- **Purpose:** GAS backend for M*Core, covering opcode parsing/encoding, literal-pool management, jump relaxation, relocation emission, and CPU/endian option handling.
- **Core state and symbols:** Global mode is driven by `cpu` (`M210`/`M340`), `target_big_endian`, `do_jsri2bsr`, and `sifilter_mode`. Literal pools are managed via `litpool[]`, `poolsize`, `poolnumber`, `poolspan`, `poolsym`, and helper labels built by `make_name`.
- **Dependencies:** Uses opcode metadata from `../opcodes/mcore-opc.h`, generic GAS expression/fix/frag interfaces, and ELF M*Core relocations from `elf/mcore.h`.
- **Instruction parsing/encoding:** `md_assemble` is a manual parser keyed by `opcode->opclass`. Helpers like `parse_reg`, `parse_creg`, `parse_psrmod`, `parse_exp`, `parse_imm`, `parse_mem`, and `parse_rt` parse operand forms and immediately emit raw 16-bit instructions or fixups. Endianness-sensitive instruction byte extraction is centralized in `INST_BYTE0/1`.
- **Literal pool integration:** `parse_rt` supports explicit bracket syntax and pooled literals; pooled references become PC-relative relocations against `poolsym + slot*4`. `dump_literals` aligns and emits the pool, optionally inserting a branch around it. Section/pseudo-op wrappers (`mcore_cons`, `mcore_stringer`, `mcore_s_text`, etc.) track code growth so pool dumping can happen before references outrun range limits.
- **Relaxation behavior:** Only conditional and unconditional jumps are relaxable here. `md_relax_table`, `md_estimate_size_before_relax`, and `md_convert_frag` expand short branches into longer `jmpi`-plus-literal sequences when needed, including alignment padding rules and emitted `BFD_RELOC_32` fixups for far targets.
- **Relocation/fixup handling:** `md_apply_fix` knows M*Core-specific PC-relative relocation encodings (`IMM11BY2`, `IMM8BY4`, `IMM4BY2`, `JSR_IMM11BY2`) and range-checks them before patching instruction bits. `tc_gen_reloc` converts fixups into `arelent`s and preserves addends.
- **Options and target behavior:** Long options toggle jsri-to-bsr rewriting, silicon-filter duplicate jump emission, CPU model, and endianness. `-cpu=210` forces big-endian; `-EL` forces little-endian and `M340`.
- **Risks / maintenance hotspots:** Literal pool placement is heuristic and intentionally cautious; comments explicitly note unsafe corners around switch tables and text-section data directives. `md_convert_frag` contains padding/length workarounds because GAS cannot shrink fragments cleanly after reserving maximum space. Parsing is ad hoc and opcode-class-driven, so correctness depends on opcode table metadata being exact.
- **Study notes:** Read `md_assemble` alongside `mcore-opc.h` opcode classes, then follow `parse_rt -> enter_literal -> dump_literals` for pool mechanics, and `md_estimate_size_before_relax`/`md_convert_frag`/`md_apply_fix` for control-transfer encoding and relocation semantics.
