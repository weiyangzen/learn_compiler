# Research: sources/binutils-gdb/gold/icf.cc

Source group: `group-000434-50db236f2439`
Grouped report: `Docs/researches/groups/group-000434-50db236f2439_research.md`

## `sources/binutils-gdb/gold/icf.cc`
Purpose: implementation of Identical Code Folding (ICF) for `gold`. It computes iterative identity hashes for foldable sections, merges sections with identical effective contents/relocations, tracks safe-folding restrictions, and extends identity with exception-handling metadata.

Important symbols/configuration:
- Top-of-file comments document the algorithm choice: “Algorithm I” (start non-identical, iterate to convergence or cutoff) is implemented; “Algorithm II” is discussed but not implemented.
- `preprocess_for_unique_sections` cheaply marks sections/groups unique via CRC32 of raw section contents or cached content strings, reducing later work.
- `get_rel_addend` extracts REL addends from section bytes for merge-section relocation identity.
- `get_section_contents` is the core identity builder. It concatenates:
  - fixed identity: section text plus non-foldable relocation descriptors,
  - iterative identity: relocation targets to foldable sections rewritten through current `kept_section_id`,
  - extra identity ranges from `Icf::extra_identity_list()` such as `.eh_frame` CIE/FDE regions.
- `match_sections` performs one ICF iteration, hashes computed identities, resolves checksum collisions by full string compare, respects alignment (`section_addraligns`), and updates folding chains.
- `is_function_ctor_or_dtor` enforces `--icf=safe` ctor/dtor-only policy using mangled-name checks.
- `Icf::add_ehframe_links` parses `.eh_frame` entries, maps FDEs/CIEs back to referenced foldable sections, and adds those regions as identity dependencies.

Dependencies:
- `Symbol_table` owns the active `Icf` instance and relocation metadata collected earlier.
- `gc.h` integration is explicit: comments state `gc_process_relocs()` populates relocation info even for non-foldable `.eh_frame`.
- `parameters->options()` controls mode: safe folding, iteration cap, printing, `--keep-unique`.
- ELF helpers and utility libs: CRC32 (`xcrc32`), demangling helpers, merge-section/string-section logic via section flags/entsize, relocation target canonicalization through `Target::function_location`.

Integration role:
- `find_identical_sections` walks input objects, filters foldable candidates (`.text`, `.gcc_except_table`, `.gnu.linkonce.t` via header helper), skips garbage-collected sections, applies safe-mode/pointer heuristics, builds section id mappings, harvests `.eh_frame` links, then runs iterative `match_sections`.
- After convergence or iteration cap, it optionally prints status and then “unfolds” any sections named by `--keep-unique`.
- Query helpers `is_section_folded`, `get_folded_section`, `unfold_section` expose the results to the rest of gold.

Risks:
- Algorithm intentionally does not guarantee detection of all equivalences; comments call out missed mutually recursive cases under Algorithm I.
- Safe folding is intentionally conservative and architecture-sensitive; comments warn that PIE/PIC ambiguity on x86-64 limits pointer-based safety reasoning.
- EH-frame preservation depends on successful parsing of `.eh_frame`; parse failure downgrades to warning and may break exception-handling equivalence guarantees.
- Identity strings incorporate section bytes and relocation descriptors directly; correctness depends on earlier relocation metadata capture being complete and ordered consistently.

Study notes:
- The most important state transition is `kept_section_id_`: identities are recomputed against current representatives until no representative changes.
- Recursive self-relocations are normalized to `"R"` so self-recursive functions can still fold.
- Merge-section relocations are handled specially by hashing pointed-to merged data, not just target symbol/section names.
