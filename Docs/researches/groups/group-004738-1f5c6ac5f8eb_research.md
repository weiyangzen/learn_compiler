## `sources/libabigail/src/abg-reader.cc`

Purpose: implements libabigail’s native ABIXML deserializer. It turns `<abi-corpus>`, `<abi-corpus-group>`, and `<abi-instr>` XML trees into in-memory IR objects such as `corpus`, `translation_unit`, types, declarations, symbol tables, and template metadata.

Important symbols/configuration:
- `abigail::abixml::reader : fe_iface` is the central parse context. It owns libxml reader state, current corpus node, declaration stack, type-id maps, XML-node-to-IR maps, suppression flags, and deferred canonicalization work.
- `read_corpus`, `read_corpus_group_from_input`, `read_translation_unit_from_input` are the top-level entry points for corpus/group/TU loading.
- `walk_xml_node_to_map_type_ids` pre-indexes XML `id` attributes so forward and recursive type references can be resolved through `build_or_get_type_decl`.
- `build_*` functions construct specific IR nodes from XML: namespace, variables, functions, typedefs, enums, classes/unions, templates, arrays, pointer/reference/member-pointer/function types, subranges, and ELF symbols.
- `handle_*` dispatchers wrap `build_*` functions and schedule post-parse canonicalization.
- `perform_type_canonicalization` calls `ir::hash_and_canonicalize_types` after the TU/corpus is fully built.
- Feature flags materially change behavior:
  - `WITH_DEBUG_SELF_COMPARISON` enables type-id/canonical-type debugging and extra mapping checks.
  - `WITH_SHOW_TYPE_USE_IN_ABILINT` records “artifact used by” relations for diagnostics.
- Version handling matters: `handle_version_attribute` reads ABIXML format version; `maybe_drop_hash_values` discards serialized hashes when the file’s format is older than the current library format.

Dependencies:
- Heavy use of libxml2 reader/tree APIs via wrappers/macros like `XML_READER_GET_ATTRIBUTE`, `XML_NODE_GET_ATTRIBUTE`, `xmlTextReaderExpand`, `xmlFirstElementChild`.
- IR/model dependencies include `abg-ir-priv.h`, `abg-corpus.h`, `abg-fe-iface.h`, symbol table loading via `abg-symtab-reader.h`, suppression logic via `abg-suppression-priv.h`, and timing/string helpers in `abg-tools-utils.h`.
- Relies on `environment` for shared builtin types (`void`, `void*`, variadic parameter), canonicalization/debug state, and type-id debugging maps.

Integration role:
- This is the bridge from persisted ABIXML ABI snapshots back into libabigail’s analysis IR.
- It also reconstructs symbol databases, alias relationships, export/undefined declaration sets, and public-interface reachability tracking, so later comparison/reporting stages can operate on a fully linked corpus.
- The reader supports both whole-corpus documents and grouped corpora, and reuses one `reader` instance across binaries in a corpus group.

Risks:
- The file is highly stateful; correctness depends on `m_corp_node`, `m_decls_stack`, XML-node maps, and deferred canonicalization staying synchronized.
- Many parse failures are enforced with `ABG_ASSERT` or `abort()`, so malformed or unexpected XML can hard-fail rather than degrade gracefully.
- Recursion/forward-reference handling is subtle: builders intentionally key partially-built recursive types early to break cycles.
- Some logic is version-compatibility-sensitive, e.g. old array-size bugs, old subrange encodings, and hash dropping across ABIXML versions.
- There appear to be debug-helper namespace/type inconsistencies in the visible code (`xml_reader::reader` vs `abixml::reader` in `WITH_SHOW_TYPE_USE_IN_ABILINT` helpers), which is worth checking against the full build context.

Study notes:
- Read this in layers: top-level corpus/TU flow first, then `reader` state/mapping helpers, then `build_type`/`handle_element_node`, then class/union/template builders.
- The two core invariants are “XML id -> XML node/IR node” and “all types are canonicalized after full graph construction”.
- Class/union parsing is the densest area: it merges redeclarations/definitions, applies access/static/virtual metadata, and updates existing types when duplicate definitions appear.
- Symbol handling is separate from IR-type construction: symbol DBs are built first, alias resolution happens before functions/vars attach symbol references.

## `sources/libabigail/src/abg-regex.cc`

Purpose: small utility layer around POSIX regex for libabigail, plus `shared_ptr` helpers and string-to-regex generation.

Important symbols/configuration:
- `sptr_utils::build_sptr<regex_t>(regex_t*)` and `sptr_utils::build_sptr<regex_t>()` specialize shared-pointer creation for `regex_t` with `regex::regex_t_deleter`.
- `regex::escape` stream operator emits a regex-escaped version of a string by prefixing special characters.
- `regex::generate_from_strings` builds a membership regex of the form `^(a|b|c)$`, escaping each input string.
- `regex::compile` wraps `regcomp(..., REG_EXTENDED)` and returns `nullptr` on failure.
- `regex::match` wraps `regexec` and returns `true` on success.

Dependencies:
- Depends on `abg-regex.h` for public regex types/helpers and `abg-sptr-utils.h` for smart-pointer utilities.
- Uses POSIX regex APIs (`regex_t`, `regcomp`, `regexec`) rather than C++ `<regex>`.

Integration role:
- Provides the low-level regex primitives likely used elsewhere in suppression matching, filtering, and name-pattern handling across libabigail.
- `generate_from_strings` is especially useful for turning exact-name sets into one compiled regex.

Risks:
- `match` assumes the compiled regex pointer is non-null; callers must check `compile` success first.
- `generate_from_strings` can create large alternation regexes for large input sets, which may affect compile/runtime cost.
- Escaping is deliberate but minimal; behavior follows POSIX extended regex assumptions.

Study notes:
- This file is intentionally narrow: memory-management glue plus a small regex convenience API.
- The “no match” sentinel pattern in `generate_from_strings` is `^_^`, chosen because it should not match normal strings under the expected regex mode.
