# Research: sources/binutils-gdb/gdb/minsyms.c

Source group: `group-000330-12dbb28d654a`
Grouped report: `Docs/researches/groups/group-000330-12dbb28d654a_research.md`

## `sources/binutils-gdb/gdb/minsyms.c`
- Purpose: implementation of GDB minimal symbol tables: creation, compaction, hashing, lookup by name/PC, function/type classification, GNU ifunc/trampoline handling, and installation of minsym tables into objfiles.
- Important symbols/config: name hashing (`msymbol_hash`, `msymbol_hash_iw`), lookup helpers (`lookup_minimal_symbol*`, `find_minimal_symbol`, `lookup_minimal_symbol_by_pc_section`), `minimal_symbol_reader::record_full/install`, compaction/hash-table rebuild helpers, and `minimal_symbol_install_worker` for parallel name/hash computation.
- Dependencies: objfiles, symtabs, demangling, language-specific name matchers, inferior/target function-descriptor resolution, overlays, TLS translation, and GDB’s parallel-for/thread utilities.
- Integration role: this is the fast symbol index used when full debug info is absent or too expensive, and it also underpins many fallback lookups even when richer symbols exist.
- Risks: correctness depends on address-sorted minsym arrays and subtle ranking rules (external vs file-local vs trampoline, text vs ifunc vs zero-sized symbols, section matching, overlapping sizes). Parallel install updates demangled names and hashes with locking around shared per-BFD state.
- Study notes: read `lookup_minimal_symbol`, `lookup_minimal_symbol_by_pc_section`, and `minimal_symbol_reader::install` first; together they explain minsym lifecycle from ingestion to hot-path lookup.
