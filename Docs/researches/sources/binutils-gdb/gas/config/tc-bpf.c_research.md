# Research: sources/binutils-gdb/gas/config/tc-bpf.c

Source group: `group-000177-d77c74ba8dea`
Grouped report: `Docs/researches/groups/group-000177-d77c74ba8dea_research.md`

## `sources/binutils-gdb/gas/config/tc-bpf.c`
- Purpose: Linux eBPF assembler backend. It supports two assembly dialects, parses instructions by matching opcode templates, encodes instructions with endianness-aware layout, installs relocations/fixups, performs branch relaxation for v4+, and annotates ELF output with ISA version.
- Important symbols/configuration: `struct bpf_insn` is the parsed instruction model; options control endianness, ISA spec (`v1`..`v4`, `xbpf`), dialect (`normal`, `pseudoc`), and relaxation; relaxation state is encoded with `RELAX_BRANCH_ENCODE`; deferred/orphan symbol lists support tentative parsing via `bpf_parse_name`; `do_relax` and `isa_spec` gate relaxation and opcode acceptance.
- Dependencies: uses opcode metadata from `opcode/bpf.h`, ELF/BFD relocations from `elf/bpf.h`, GAS expression/fix/frag APIs, and DWARF emission. Target endianness affects both encoded instruction fields and selected `TARGET_FORMAT`.
- Integration role: `md_assemble` is the core dispatcher, trying opcode templates until one matches the input string for the chosen dialect. `add_fixed_insn` vs `add_relaxed_insn` decide whether to emit immediate fixups or a machine-dependent frag for later branch expansion. `md_convert_frag` rewrites relaxable branches, `md_apply_fix` converts byte offsets into BPF instruction-unit displacements, and `bpf_elf_final_processing` sets ELF ISA flags.
- Risks: pseudoc syntax forces template-by-template parsing with deferred symbol creation, so diagnostics and performance depend on partial-match logic; branch relaxation is narrow and instruction-form specific; endianness handling is nontrivial because BPF fields are laid out in mixed byte groups and register nibbles swap in little-endian mode; pseudo-call handling mutates the SRC nibble during fix application.
- Study notes: read `md_assemble` and the template tags (`%dr`, `%i32`, `%d16`, etc.) first; then inspect `encode_insn` and `install_insn_fixups`; finish with `md_convert_frag` to see exactly how `JA` and conditional jumps grow into longer sequences.
