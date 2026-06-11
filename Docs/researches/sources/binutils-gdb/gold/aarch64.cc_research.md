# Research: sources/binutils-gdb/gold/aarch64.cc

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gold/aarch64.cc`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gold/aarch64.cc/chunk-a67e638ef5ce-00001-of-00002_research.md` |
| 2 | 262144-276553 | `Docs/researches/chunks/sources/binutils-gdb/gold/aarch64.cc/chunk-a67e638ef5ce-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a67e638ef5ce-00001-of-00002`

## `sources/binutils-gdb/gold/aarch64.cc` (chunk 1/2)

**Purpose**

This chunk implements most of gold’s AArch64 target backend glue: instruction decoding helpers, GOT/PLT construction, branch/erratum stub generation, TLS relocation optimization, target-specific relocation application, and AArch64-specific object/section wrappers used during relaxation and final link.

**Important symbols and configuration**

- `AARCH64_GOTPLT_RESERVE_COUNT = 3`: reserves the first `.got.plt` entries for the dynamic linker ABI.
- `AArch64_insn_utilities<big_endian>`: bitfield/extraction helpers for AArch64 instructions, plus recognizers for `adr`, `adrp`, branches, load/store classes, TLS-related `mrs tpidr_el0`, and erratum-relevant patterns.
- Stub kinds:
  - `ST_ADRP_BRANCH`: short branch veneer using `adrp/add/br`.
  - `ST_LONG_BRANCH_ABS`: absolute-address long branch veneer.
  - `ST_LONG_BRANCH_PCREL`: PIC-safe long branch veneer.
  - `ST_E_843419`, `ST_E_835769`: Cortex-A53 erratum stubs.
- `Output_data_got_aarch64`: extends generic GOT writing with static-link TLS reloc fixups (`R_AARCH64_TLS_DTPREL64`, `R_AARCH64_TLS_TPREL64`).
- `Stub_template_repertoire`: singleton repository of hard-coded instruction templates for all stub kinds.
- `Stub_base`, `Reloc_stub`, `Erratum_stub`, `E843419_stub`, `Stub_table`: core relaxation/stub machinery.
- `AArch64_relobj`: target-specific relocatable object wrapper; owns per-section stub-table associations and mapping-symbol data used by erratum scanners.
- `AArch64_input_section` / `AArch64_output_section`: relaxed input sections and grouping logic for placing stub tables.
- `Target_aarch64`: main target backend. Important state includes GOT/PLT sections, dynamic reloc sections, TLS descriptor bookkeeping, stub tables, and a map of converted relaxed input sections.
- `Output_data_plt_aarch64` and `Output_data_plt_aarch64_standard`: PLT section builder with hard-coded AArch64 PLT instruction sequences.
- `AArch64_relocate_functions`: low-level relocation patchers for data/instruction fields.

**Dependencies visible in this chunk**

- Core gold infrastructure: `layout.h`, `output.h`, `object.h`, `symtab.h`, `target.h`, `target-reloc.h`, `copy-relocs.h`, `gc.h`, `icf.h`, `tls.h`.
- ELF/AArch64 ABI helpers: `elfcpp.h`, `aarch64.h`, `aarch64-reloc-property.h`.
- Relocation properties come from the global `aarch64_reloc_property_table`, which drives instruction-field selection and overflow checks.
- TLS, PLT, dynamic relocation behavior is heavily parameterized through `parameters->options()` and output kind (`shared`, `pie`, `relocatable`, static link, erratum flags, `--stub-group-size`, etc.).

**Integration role**

- **Relaxation/stub pipeline**
  - `Target_aarch64::do_relax()` groups executable input sections, converts selected ones into relaxed sections, creates stub tables, scans relocations for branch stubs, scans text spans for Cortex-A53 errata, and repeats until stub sizes stabilize.
  - `AArch64_output_section::group_sections()` chooses stub-table owners and rewrites input sections into relaxed sections.
  - `AArch64_relobj::scan_sections_for_stubs()` drives both relocation-stub discovery and erratum scanning.
- **Erratum handling**
  - Mapping symbols (`$x`, `$d`) are recorded in `do_count_local_symbols()`.
  - Erratum scanners work only over executable instruction spans.
  - During relocation, `fix_errata_and_relocate_erratum_stubs()` either patches code directly or rewrites the offending instruction into a branch-to-stub, then relocates the stub body.
  - `try_fix_erratum_843419_optimized()` can replace `adrp` with `adr` to avoid inserting a branch stub when range permits.
- **GOT/PLT and dynamic relocation emission**
  - `got_section()`, `make_plt_section()`, `rela_dyn_section()`, `rela_irelative_section()`, and TLSDESC helpers lazily create linker output sections and populate ABI-mandated entries.
  - PLT generation supports normal functions, `STT_GNU_IFUNC`, lazy resolver TLSDESC entries, and static-link `__rela_iplt_*` symbols.
- **Relocation scan/application**
  - `Scan::local/global()` decide whether relocations need GOT/PLT entries, dynamic relocs, copy relocs, TLS transformations, or IFUNC-specific handling.
  - `Relocate::relocate()` applies instruction/data relocations, consults PLT indirection where needed, and invokes `maybe_apply_stub()` for out-of-range branches.
  - TLS relocations are optimized aggressively (`GD/LD/IE -> LE`, `TLSDESC -> IE/LE`) by rewriting actual instruction sequences.

**Key implementation details worth studying**

- `Reloc_stub::stub_type_for_reloc()` is the high-level branch veneer selector:
  - use no stub if `CALL26/JUMP26` target is in range,
  - else try `ST_ADRP_BRANCH`,
  - else choose PIC or non-PIC long-branch templates based on output mode.
- `Stub_table` stores:
  - reloc stubs in a hash map keyed by `(type, symbol-or-local, addend)`,
  - erratum stubs in an ordered set keyed by `(object, section, offset)`.
- `AArch64_relobj::convert_input_section_to_relaxed_section()` forces relocations to run after section writes, because generated stubs themselves must be relocated afterward.
- PLT entries are emitted by copying fixed instruction templates and patching immediates with `adrp`, low-12 loads/adds, or GOT pointer initialization.
- `AArch64_relocate_functions` centralizes bitfield patching for immediate-bearing instructions and also exposes specialized helpers like `adrp()`, `adr()`, `movnz()`, and `construct_b()`.

**Risks and fragile areas**

- **Instruction-sequence assumptions**: TLS relaxations (`tls_gd_to_le`, `tls_ld_to_le`, `tls_ie_to_le`, `tls_desc_gd_to_*`) require exact compiler-emitted instruction sequences. Deviations cause hard errors.
- **Binary patching by raw encodings**: many paths rewrite instructions by masks and literal opcodes; correctness depends on exact ABI encodings and endianness-aware writes.
- **Relaxation ordering/statefulness**: stub sizes and section addresses are recomputed across passes; stale addresses are explicitly repaired for erratum stubs. This is easy to break if another pass changes layout assumptions.
- **Erratum validity depends on mapping symbols**: scanning skips non-`$x` spans, so incomplete or unusual mapping symbols could suppress fixes.
- **GOT/TLS static-link special cases**: static TLS relocations are written directly into GOT contents in `Output_data_got_aarch64::do_write()`, with undefined/discarded symbol checks that can fail late.
- **Potentially surprising ABI behavior**:
  - `_GLOBAL_OFFSET_TABLE_` size/value is adjusted at finalize time and may be biased by `0x8000` for large GOTs.
  - IFUNC handling intentionally routes some references through PLT/IRELATIVE to preserve function-pointer equality semantics.

**Study notes**

- Follow the control flow in this order:
  1. `Target_aarch64::do_relax`
  2. `AArch64_output_section::group_sections`
  3. `AArch64_relobj::scan_sections_for_stubs`
  4. `Target_aarch64::scan_reloc_for_stub`
  5. `Stub_table::{add_*, relocate_*}`
  6. `Relocate::relocate` and `relocate_tls`
- For ABI-sensitive reading, the most important tables/helpers are:
  - `Stub_template_repertoire`
  - `Target_aarch64::aarch64_info` specializations
  - `aarch64_howto`
  - `AArch64_relocate_functions`
- This chunk ends partway through `Target_aarch64::relocate_section`, so any later relocation cases or final backend wiring are not visible here.

### Chunk 2: `chunk-a67e638ef5ce-00002-of-00002`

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
