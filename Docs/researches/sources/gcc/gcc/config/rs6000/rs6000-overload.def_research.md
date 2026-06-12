# Research: sources/gcc/gcc/config/rs6000/rs6000-overload.def

## Purpose

This file is a declarative overload catalog for GCC's PowerPC/RS6000 vector and scalar built-ins. Its header defines a stanza-based mini-language where each stanza groups all typed overload forms for one overloaded builtin name, pairing a public ABI-facing alias with the backend builtin symbol and, optionally, an `#ifdef` guard for generated definitions. The table is large and broad in scope: the file contains 461 overload stanzas covering BCD operations, decimal floating point helpers, crypto intrinsics, Altivec/VSX vector arithmetic, loads/stores, comparisons, permutation/shuffle operations, and a late section dedicated to deprecated overloads that are retained for compatibility.

## Important APIs And Data Structures

The primary data structure is the stanza header:

```text
[<overload-id>, <abi-name>, <builtin-name>[[, <ifdef>]] ]
```

The header comment states the role of each field:

- `overload-id` is the unique internal identifier used in the overloaded builtin enumeration.
- `abi-name` is the name emitted as a macro in `rs6000-vecdefines.h`, unless it is `SKIP`.
- `builtin-name` is the backend builtin symbol that the overload resolves to.
- `ifdef` is an optional preprocessor guard, intended for narrow cases such as `__PPU__`.

Each overload instance then uses a two-line record:

```text
<return-type> <internal-name> (<argument-list>);
  <bif-id> [<unique-overload-id>]
```

Important conventions embedded in the file:

- The second line's first token must match a builtin identifier defined elsewhere; the comment explicitly names `rs6000-builtin-new.def` as the source of those IDs.
- The optional second token exists to make otherwise-colliding overload variants unique. The comment explains this is needed when a single builtin accepts multiple source-language type spellings that collapse to the same machine mode, with overload resolution relying on `fold_convert` to hide some vector type mismatches.
- `SKIP` suppresses generation of an ABI macro even though the overload remains part of the backend overload table. This appears in crypto helpers, predicate-style compare helpers, some decimal helpers, and other internal-only names.
- The file deliberately records deprecated signatures inline. Early stanzas sometimes append a `; The following variants are deprecated.` block after the main forms, while a much larger compatibility section begins near line 5019 under a banner stating these overloads "should never have existed at all."

Representative API patterns visible in the table:

- `VEC_ADD` maps many element types to one overloaded name, reusing opcode families like `VADDUBM`, `VADDUHM`, `VADDUWM`, `VADDUDM`, `VADDUQM`, `VADDFP`, and `XVADDDP`.
- `VEC_LVLX`/`VEC_LVRX` and related store forms show how one operation is materialized for vector-pointer and scalar-pointer spellings, each with distinct unique overload IDs.
- `VEC_XXPERMDI` and `VEC_XXSLDWI` show a dense VSX-style family where one backend builtin symbol is specialized across many vector element types using alternate unique IDs.

## Control Flow

This file does not contain executable control flow; its "flow" is the order-dependent consumption expected by GCC's RS6000 builtin-generation machinery.

1. A parser reads the file stanza by stanza.
2. For each stanza, it records the overloaded builtin family identified by the bracketed header.
3. For each prototype/mapping pair under that header, it registers one callable type signature and associates it with a backend builtin ID.
4. If a second token is present on the mapping line, that token becomes the unique overload discriminator instead of reusing the builtin ID.
5. If the stanza has a non-`SKIP` ABI name, the generator can emit a user-visible macro alias in `rs6000-vecdefines.h`; if an `ifdef` field is present, that alias emission is guarded.
6. At frontend resolution time, comments indicate the overload resolver may accept nominal vector type mismatches by inserting `fold_convert`, so the declarative entries here are part of a more permissive mode-based matching scheme rather than a strict source-type equality check.

The file also documents a notable exceptional path: comments above `VEC_ADDE` and `VEC_ADDEC` say those entries are currently ignored by `altivec_resolve_overloaded_builtin`, but the legal builtin forms still need to be registered here. That means this file can intentionally contain declarations that participate in generated tables even when one resolver path does not currently consult them.

Structurally, the file has two phases:

- The main body defines the supported overload families, often mixing current and inline-deprecated variants within the same stanza.
- The final section, beginning around line 5019, is a compatibility graveyard of deprecated overloads with dedicated `*_DEPR*` unique IDs. A scan of the file shows 438 `DEPR`-suffixed identifiers, indicating compatibility baggage is a first-class maintenance concern in this catalog.

## Dependencies

Direct dependencies named by this file's own comments and entries:

- `rs6000-builtin-new.def`: the mapping line's builtin ID must correspond to a token defined there.
- `rs6000-vecdefines.h`: `abi-name` values are described as the source for generated macro definitions in that header.
- `altivec_resolve_overloaded_builtin`: cited in comments for `VEC_ADDE` and `VEC_ADDEC` as a consumer whose current behavior does not fully align with the table.
- `fold_convert`: explicitly named as part of overload resolution behavior for vector type mismatches.
- Preprocessor target symbols such as `__PPU__`: used as generation guards for selected ABI aliases.

There are also implicit schema dependencies:

- Type aliases such as `vsc`, `vuc`, `vss`, `vui`, `vsq`, `vuq`, `vf`, and `vd` must be understood by the parser and the surrounding RS6000 builtin infrastructure.
- Builtin symbols like `__builtin_vec_add`, `__builtin_vec_lvlx`, and `__builtin_vsx_xxpermdi` must already exist in the backend's builtin namespace for these overload mappings to be meaningful.

## Integration Points

The file sits at the boundary between user-facing intrinsic names and backend builtin implementations.

- User/API layer: `abi-name` values become preprocessor aliases for vector intrinsic spellings when not marked `SKIP`.
- Frontend overload resolution: typed entries define the legal call signatures that the resolver can match against source expressions.
- Backend builtin dispatch: mapping lines connect each matched signature to a concrete builtin ID/opcode family.
- Target gating: optional guards such as `__PPU__` restrict some aliases to specific compilation environments. There are 9 `__PPU__`-guarded stanzas in this file, concentrated around load/store helper families like `VEC_LVLX`, `VEC_LVRX`, `VEC_STVLX`, and `VEC_STVRX`.
- Compatibility layer: deprecated entries preserve historical spellings and type combinations while isolating them with dedicated unique IDs.

The 35 `SKIP` headers show that not every overload family is meant to surface as a macro alias. Some entries exist only to support backend naming or internal overload registration without adding another public-facing define.

## Risks

- Schema fragility: this file relies on a strict line-oriented grammar with paired prototype/mapping records. A malformed stanza, misplaced blank line, or mismatched token can break code generation rather than a normal compilation path.
- Cross-file consistency risk: builtin IDs must stay synchronized with `rs6000-builtin-new.def`, and ABI names must stay aligned with whatever generates `rs6000-vecdefines.h`.
- Resolver divergence: the comments about `VEC_ADDE` and `VEC_ADDEC` being ignored by `altivec_resolve_overloaded_builtin` suggest the declarative catalog and the runtime resolver can drift apart.
- Compatibility sprawl: the large number of `DEPR` variants increases maintenance cost and raises the chance of accidentally preserving, reviving, or mis-prioritizing obsolete signatures.
- Type-mode ambiguity: the file relies on mode-based compatibility with `fold_convert` for some vector mismatches. That is practical, but it also makes overload behavior less obvious and can hide distinctions between signed, unsigned, and boolean vector spellings.
- Guarding limitations: the header warns that `#define`-based alias emission cannot be overridden by `__attribute__((target))`, so misuse of the optional `ifdef` field can freeze target availability decisions too early.

## Test/Build Signals

Signals present in the file itself indicate how this catalog is expected to participate in builds:

- The file is designed for machine consumption, not manual inclusion in compiled code. Its header fully specifies the accepted grammar and whitespace rules, which is a strong sign that generator/parser validation is part of the build path.
- The repeated references to generated `rs6000-vecdefines.h` macros indicate one build artifact derived from this file.
- The requirement that mapping tokens match identifiers in `rs6000-builtin-new.def` implies a build-time consistency check, whether explicit or via parser failure when the tables are combined.
- Inline TODO comments around `VEC_ADDE` and `VEC_ADDEC` are maintenance signals: these entries are intentionally kept despite imperfect resolver usage, so regression testing around those builtin forms is likely important.
- The dedicated deprecated section is itself a compatibility signal. Even incorrect historical overloads are preserved, which suggests GCC's test surface likely includes legacy intrinsic spellings and old pointer/type combinations.

From this file alone, the safest assumption is that breakage here would appear as generation failures, missing/incorrect intrinsic macros, or overload-resolution regressions in RS6000 builtin tests rather than as isolated runtime bugs.
