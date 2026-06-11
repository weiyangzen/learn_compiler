## `sources/libabigail/src/abg-dwarf-reader.cc`

This chunk is the front half of libabigail’s DWARF-to-IR reader. It defines machinery for reading ELF/DWARF data, resolving symbols, building `abigail::corpus` / translation-unit IR, tracking DIE origins, canonicalizing equivalent DIEs, and handling delayed type/declaration fixups.

Important visible symbols include `abigail::dwarf::reader`, `die_source`, `offset_type`, `imported_unit_point`, `expr_result`, `dwarf_expr_eval_context`, and `offset_pairs_stack_type`. The `reader` derives from `elf_based_reader` and owns most corpus-building state: DIE-to-artifact maps, pretty-name caches, canonical DIE maps, WIP class/function-type maps, declaration-only class/enum queues, DIE parent maps, imported-unit maps, late-canonicalization queues, and debug/stat counters.

The main integration path is `reader::read_corpus()`, which first loads generic ELF corpus data through `elf::reader::read_corpus(status)`, validates debug info / alternate debug info presence, then delegates to `read_debug_info_into_corpus()`. That routine marks corpus origin as `DWARF_ORIGIN`, sets soname/needed/architecture/symtab, optionally restricts Linux kernel analysis to exported interfaces, builds DIE parent maps, walks compile units with `dwarf_next_unit`, builds translation units via `build_translation_unit_and_add_to_ir`, resolves declaration-only classes/enums, fixes virtual functions missing symbols, merges members across same-name classes, performs late type canonicalization, and sorts corpus functions/variables.

The file depends heavily on elfutils/libdw/libelf APIs: `Dwarf`, `Dwarf_Die`, `Dwarf_Attribute`, `Dwarf_Op`, `dwarf_next_unit`, `dwarf_offdie`, `dwarf_offdie_types`, `dwarf_attr_integrate`, `dwarf_form*`, `dwarf_getlocation`, `Elf`, `Elf_Scn`, `Elf_Data`, `GElf_*`, and ELF hash helpers. Libabigail dependencies include internal IR/corpus/suppression headers, symtab reader, ELF helpers, tools timers, interned strings, smart-pointer utilities, and canonicalization/hash APIs.

Symbol lookup is implemented through GNU hash, SysV hash, and full symtab scan paths. `lookup_symbol_from_elf()` prefers hash-table lookup only when demangling is not requested; otherwise it falls back to scanning the symbol table. GNU hash support is built around `gnu_ht`, `setup_gnu_ht`, `bloom_word_at`, and `lookup_symbol_from_gnu_hash_tab`. Public function lookup filters symbols to function/IFUNC/common types with global or weak binding.

Canonicalization is a major concern. The reader computes pretty or qualified DIE representations, groups potentially equivalent DIEs by interned representation, compares DIEs structurally with `compare_dies` / `compare_dies_during_canonicalization`, and caches canonical offsets separately for type and declaration DIEs per DIE source. `offset_pairs_stack_type` tracks recursive aggregate comparisons, redundant type pairs, dependency relationships, and cancellation of propagated canonical types when later comparison proves inequality.

The chunk also includes many DIE classifier/accessor helpers: language checks, anonymous DIE/data-member detection, string/constant/flag/reference attributes, origin DIE traversal, declaration locations, size/access/publicness tests, type/decl tag classification, pointer/reference/typedef peeling, method/`this` pointer detection, virtuality, inline status, and fast string-attribute comparison. These helpers form the low-level ABI interpretation layer for later IR builders.

Risks and study notes:
- The SysV hash lookup is explicitly documented as untested and “not known to work”; treat it as risky ABI tooling code.
- Many paths use `ABG_ASSERT` on external DWARF/ELF structure assumptions, so malformed or unusual binaries may abort rather than fail softly.
- State is dense and source-partitioned; mistakes in `die_source` handling can mix primary, alternate, and type-unit DIE offsets.
- Canonicalization depends on pretty representations plus structural comparison; changes to naming/printing helpers can affect type identity.
- `offset_pairs_stack_type::get_dependant_types` appears to recurse with the original pair `p` rather than each dependent pair when computing transitive closure, which is worth reviewing in the full file.
- The chunk ends mid-way through DWARF location-expression evaluation, so later operation handling and IR builder implementations are not visible here.
