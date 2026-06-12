# Research: sources/gcc/gcc/config/rs6000/rs6000-builtins.def

## Purpose

This file is the declarative source of truth for PowerPC/RS6000 builtin definitions in GCC. It does not implement expansion logic directly; instead, it describes which builtins exist, the target-gating conditions under which they are visible, their C-level prototypes, their internal builtin identifiers, the RTL pattern or helper name used during lowering, and any special expansion attributes. The opening block documents the grammar and makes clear that code is generated from this file and that each builtin name must be unique because generated code will call `def_builtin` once per name.

The file is organized into architecture and feature stanzas such as `[always]`, `[power5]`, `[altivec]`, `[vsx]`, `[power9-vector]`, `[crypto]`, `[mma]`, and `[future]`. That layout mirrors the RS6000 feature matrix: ancient scalar builtins live in early stanzas, vector and VSX families are grouped by ISA level, and newer matrix/AES paired operations are isolated behind later predicates.

## Important APIs/Data Structures

The central data model is a small DSL rather than C structs:

- A stanza header like `[altivec]` or `[mma]` gates every builtin that follows until the next stanza.
- Each builtin uses a two-line record:
  - A prototype line describing return type, public builtin name, and argument list.
  - An attribute line carrying a unique internal builtin ID, an expansion pattern/helper name, and an attribute set.
- The type vocabulary is constrained and documented in the file. It covers scalar base types, vector aliases such as `vsc`, `vsi`, `vd`, `v256`, `v512`, pointer forms, and immediate-operand restrictions like `const int<5>` or `const int[0,3]`.
- The attribute taxonomy is also part of the file’s API. Attributes like `extract`, `ldvec`, `stvec`, `pred`, `mma`, `quad`, `pair`, `cpu`, `ibm128`, and `nosoft` tell later RS6000 code paths that the builtin needs custom expansion or target validation.

Representative API families visible in the file:

- Core CPU/runtime builtins in `[always]`: `__builtin_cpu_init`, `__builtin_cpu_is`, `__builtin_cpu_supports`, `__builtin_ppc_get_timebase`, floating-point state helpers, and IBM/IEEE 128-bit packing helpers.
- Classic Altivec families in `[altivec]`: load/store builtins, arithmetic, comparisons, masks, and permutation-oriented interfaces.
- VSX-specific additions in `[vsx]`: vector double/vector long long variants, extraction hooks like `__builtin_vec_ext_v2df`, and VSX compare/concatenate helpers.
- MMA in `[mma]`: a clear pairing between user-facing by-reference APIs such as `__builtin_mma_xxsetaccz (v512 *)` and internal value-returning forms such as `__builtin_mma_xxsetaccz_internal ()`, marked with `mmaint` when front-end or gimplification help is required.

## Control Flow

Although this file is declarative, it encodes the control flow that the RS6000 builtin generator and expander follow:

1. A consumer reads the file stanza by stanza.
2. The stanza predicate decides whether a builtin family is eligible for the current target feature set.
3. For each two-line record, the generator creates builtin metadata from the prototype and attribute line.
4. The generated tables later map user calls to the internal builtin ID and then to the named RTL pattern/helper such as `rs6000_mffs`, `altivec_lvebx`, `vector_eqv4sf`, or `mma_xvf32ger`.
5. If attributes are present, later expansion code takes non-default paths. For example:
   - `extract` means the builtin participates in vector element extraction handling rather than a direct RTL mapping.
   - `ldvec` and `stvec` mark load/store families that need Altivec-specific semantics.
   - `pred` identifies predicate-style compare builtins that need comparison-condition handling.
   - `mma`, `quad`, `pair`, and `mmaint` split MMA builtins between direct instruction mappings and front-end/internal-call mediated lowering.

The long section comments also describe an important control-flow distinction between direct builtins in this file and overloaded APIs handled elsewhere. A small set of entries here can serve as the backing implementation for a larger overloaded surface defined in `rs6000-overload.def`.

## Dependencies

Dependencies are expressed by contract rather than by `#include`:

- The file depends on a parser/generator that understands its documented grammar and emits builtin tables plus `def_builtin` calls.
- The `<bif-pattern>` field depends on matching RTL `define_expand` or `define_insn` names, or on named helper functions used by the RS6000 backend.
- The documented cross-reference to `rs6000-overload.def` means this file is only one side of the PowerPC intrinsic surface: it provides concrete typed implementations, while overload metadata layers user-facing polymorphism on top.
- Attributes imply downstream dependencies in RS6000 expansion code. For example, `extract`, `ldvec`, `stvec`, `pred`, `cpu`, and `mma` only make sense if later C/front-end or backend logic recognizes them.

## Integration Points

This file integrates with several RS6000 subsystems:

- Builtin registration: internal IDs such as `CPU_SUPPORTS`, `VADDFP`, `VEC_EXT_V2DF`, or `XXSETACCZ_INTERNAL` are the stable handles used in generated enums/tables.
- Overload resolution: comments explicitly note that overload machinery bridges between this file and `rs6000-overload.def`.
- Front-end special cases: entries marked `extract` line up with vector extraction handling in the RS6000 C front-end; CPU-query builtins marked `cpu` align with special runtime/target support handling; MMA `mmaint` forms indicate nontrivial GIMPLE-time or helper-based lowering.
- Target feature gating: stanza names correspond closely to target macros and ISA flags used elsewhere in the RS6000 port, so availability decisions in the backend and preprocessor must stay consistent with this file.

## Risks

- Name uniqueness is a hard invariant. The file states that each `<bif-name>` must be unique because generated code can register it only once.
- Type/pattern mismatches are easy to introduce. The comments warn that the builtin type signature must match the RTL pattern’s modes; mistakes here would surface late as expansion failures or wrong-code risks.
- Attribute drift is a maintenance hazard. Expansion-side code relies on attributes to trigger special behavior, so adding a builtin without the right attribute can silently route it through the wrong lowering path.
- Stanza gating can become inconsistent with real hardware support if a builtin is placed under the wrong predicate or if backend support evolves without updating the DSL.
- The MMA section carries elevated complexity because it mixes by-reference public APIs, internal value-returning forms, and `quad`/`pair` register-shape constraints.

## Test/Build Signals

- The file is self-validating to a limited extent through its grammar comments: malformed type spellings, missing braces, duplicate names, or illegal stanza structure should fail generation rather than compile silently.
- Immediate-operand restrictions such as `const int<5>` and `const int[0,3]` are explicit signals that compile-time argument validation is expected downstream.
- The breadth of stanza coverage is a build signal in itself: `[always]` through `[future]` shows that one generated table must support old scalar targets, Altivec/VSX vectors, transactional memory, decimal floating point, crypto, POWER10, and MMA.
- Internal helper names like `nothing`, `rs6000_get_timebase`, `vector_eqv4sf`, and `mma_xvf64gerpp` show whether lowering is expected to be direct, helper-mediated, or deferred to special front-end handling.
