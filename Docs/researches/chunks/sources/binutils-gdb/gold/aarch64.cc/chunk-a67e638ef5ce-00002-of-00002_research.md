## `sources/binutils-gdb/gold/aarch64.cc` (chunk `a67e638ef5ce-00002-of-00002`)

Purpose: this chunk covers AArch64 target-side relocation handling for `gold` during relocatable links and `--emit-relocs`, plus ARM erratum detection/stub creation for errata `843419` and `835769`, and final target registration for AArch64 ELF variants.

Important symbols/configuration:
- `Target_aarch64<size, big_endian>::scan_relocatable_relocs`, `emit_relocs_scan`, `relocate_relocs`: thin wrappers around generic `gold::scan_relocatable_relocs` / `gold::relocate_relocs`, specialized with `elfcpp::SHT_RELA` and default AArch64 relocation classifiers/strategies.
- `needs_special_offset_handling` and `Output_relaxed_input_section`: when relaxation has split/remapped input sections, relocation and view pointers are rebased to the relaxed subsection before processing.
- `is_erratum_843419_sequence` and `is_erratum_835769_sequence`: instruction-pattern recognizers using `Insn_utilities` helpers. They encode conservative safety rules, especially for dependency detection in `835769`.
- `create_erratum_stub`: central helper that deduplicates stub creation via `stub_table->find_erratum_stub(...)`, populates erratum metadata, and sets stub destination to the instruction immediately after the erratum site.
- `scan_erratum_835769_span` scans every instruction pair in a span; `scan_erratum_843419_span` scans only page-end candidate offsets (`0xff8`/`0xffc`) and supports an optional non-branch instruction between the triggering instructions.
- `Target_selector_aarch64<32/64, be/le>` specializations register four ELF targets: `elf32/64-{little,big}aarch64`.

Dependencies:
- Generic gold relocation framework: `gold::scan_relocatable_relocs`, `gold::relocate_relocs`, `gold::relocate_section`, default classify/strategy templates.
- AArch64-specific infrastructure: `AArch64_relobj`, `The_stub_table`, `The_erratum_stub`, `E843419_stub`, `AArch64_insn_utilities`, `Insn_utilities`.
- ELF typing/config: `elfcpp::SHT_RELA`, `elfcpp::EM_AARCH64`, `elfcpp::Swap`, `Elf_Off`, `Elf_Addr`.

Integration role:
- This is target glue between generic linker passes and AArch64-specific policy.
- Relocation functions ensure relaxed subsection address ranges are honored before generic relocation code runs.
- Erratum scanners feed stub tables that later alter code generation/layout to route around problematic instruction sequences.
- Target selectors make the implementation discoverable by the linker for all AArch64 ELF endianness/word-size combinations.

Risks:
- Offset rebasing around relaxed input sections depends on strong address/size invariants guarded only by `gold_assert`; malformed state in non-assert builds could misplace relocation writes.
- Erratum detection is intentionally conservative; comments acknowledge possible over-fixing/reporting, which may increase stub count or alter layout more than necessary.
- `scan_erratum_843419_span` relies on exact page-offset stepping logic; mistakes here would silently miss eligible sequences near boundaries.
- Raw `reinterpret_cast<Insntype*>` reads from `input_view` assume valid alignment/access properties for the platform and mapped buffer.

Study notes:
- The relocation wrappers are mostly template specialization points; the AArch64-specific logic here is primarily subsection rebasing.
- For errata, study the instruction helper predicates first (`is_adrp`, `aarch64_mem_op_p`, `aarch64_ldst_uimm`, `aarch64_mlxl`, branch predicates), then map how recognized sequences turn into stub metadata.
- The distinction between `843419` and `835769` scanning strategy is important: page-boundary-local optimization for `843419`, full linear scan for `835769`.
- The final selector instances are static registration objects, a common `gold` pattern for target discovery.
