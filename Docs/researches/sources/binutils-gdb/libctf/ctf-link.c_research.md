# Research: sources/binutils-gdb/libctf/ctf-link.c

Source group: `group-000514-6adc5d1e3845`
Grouped report: `Docs/researches/groups/group-000514-6adc5d1e3845_research.md`

## `sources/binutils-gdb/libctf/ctf-link.c`
- Purpose: implements high-level CTF linking: collecting input archives/dicts, optional CU remapping, deduplicating types, merging variables/symbols, and writing final CTF file/archive outputs.
- Important symbols/configuration:
  - `ctf_link_input_t`: tracks each link input by filename/archive/dict and insertion order `n`.
  - Input management: `ctf_link_add_ctf`, `ctf_link_add_ctf_internal`, `ctf_link_lazy_open`.
  - CU mapping/output management: `ctf_link_add_cu_mapping`, `ctf_create_per_cu`, `ctf_new_per_cu_name`.
  - Deduplicating pipeline: `ctf_link_deduplicating_count_inputs`, `...open_inputs`, `...variables`, `...syms`, `...per_cu`, `ctf_link_deduplicating`.
  - Output/write helpers: `ctf_link_add_strtab`, `ctf_link_add_linker_symbol`, `ctf_link_shuffle_syms`, `ctf_link_write`.
  - Customization hooks: member name changer and variable filter setters.
- Dependencies:
  - Heavy use of dynhash/dynset from `ctf-hash.c`.
  - Depends on dedup APIs declared in `ctf-impl.h`: `ctf_dedup`, `ctf_dedup_emit`, `ctf_dedup_fini`, `ctf_dedup_type_mapping`.
  - Uses archive/dict open/close APIs, symbol iteration/lookups, string interning, error/warning reporting.
- Integration role:
  - This is the orchestration layer between loaded inputs (`ctf-open*.c`), type/name resolution (`ctf-lookup.c`), and dedup internals.
  - It populates many `ctf_dict` link-state fields defined in `ctf-impl.h`: `ctf_link_inputs`, `ctf_link_outputs`, CU mapping hashes, shuffled dynsym state, and per-CU parent/child relations.
- Risks / edge cases:
  - Ownership is subtle: inputs may be lazy-opened archives, direct dict short-circuits (`clin_fp`), or renamed intermediates; cleanup paths are complex.
  - `ctf_link()` sets `fp->ctf_flags |= LCTF_LINKING & LCTF_STRICT_NO_DUP_ENUMERATORS;`, which bitwise-ANDs instead of OR-ing both flags; as written this only sets common bits, likely not the intended “set both” semantics.
  - Many paths rely on `ctf_next_t` iteration ending with `ECTF_NEXT_END`; unexpected iterator errors abort whole link phases.
  - Symbol linking is intentionally incomplete for CU-mapped links.
- Study notes:
  - There are effectively two link modes here: ordinary dedup link, and CU-mapped two-phase link.
  - `ctf_link_write` writes a plain dict if there are no per-CU outputs, otherwise constructs a CTF archive and can rename members late.
