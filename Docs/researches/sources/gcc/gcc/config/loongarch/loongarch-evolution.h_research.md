# Research: sources/gcc/gcc/config/loongarch/loongarch-evolution.h

## Purpose
This generated header defines the shared metadata model for LoongArch ISA-evolution features. It describes how CPUCFG bits map to evolution option masks, which CPUCFG words are worth caching, and which feature indices and predicate macros the rest of the port can rely on.

## Important APIs/data structures
- `cpucfg_map[]`: compile-time mapping from `(cpucfg word, bit)` to `OPTION_MASK_ISA_*` evolution bits.
- `cpucfg_useful_idx[]`: the subset of CPUCFG words the native-probing code caches.
- `N_CPUCFG_WORDS = 20`: cache-size constant used by native probing.
- `enum { EVO_FRECIPE, ... , N_EVO_FEATURES }`: canonical feature ordering.
- Predicate macros:
  - `ISA_HAS_FRECIPE`
  - `ISA_HAS_DIV32`
  - `ISA_HAS_LAM_BH`
  - `ISA_HAS_LAMCAS`
  - `ISA_HAS_SCQ`
  - `ISA_HAS_LD_SEQ_SA`
- Extern declarations for `la_evo_feature_masks`, `la_evo_macro_name`, and version arrays.

## Control flow
The header itself is declarative. Its practical control-flow role is to let consumers branch on feature predicates derived from `la_target.isa.evolution`, iterate cached CPUCFG indices, and translate hardware CPUCFG bits into option-mask state through `cpucfg_map`.

## Dependencies
- `options.h` for `OPTION_MASK_ISA_*`.
- GCC host type definitions like `HOST_WIDE_INT`.
- The generated implementation file `loongarch-evolution.cc`.

## Integration points
- `loongarch-cpu.cc` uses `cpucfg_map`, `cpucfg_useful_idx`, and `N_CPUCFG_WORDS` to probe native evolution features.
- `loongarch-c.cc` uses `N_EVO_FEATURES`, predicate macros, and the runtime arrays to emit builtin macros and ISA version numbers.
- Any option or builtin gating code can consume the predicate macros against `la_target.isa.evolution`.

## Risks
- The header is split by `#if !defined(IN_LIBGCC2) && !defined(IN_TARGET_LIBS) && !defined(IN_RTS)`, so consumers in restricted runtime builds do not see the full metadata. Incorrect include context could hide needed declarations.
- Feature predicates are raw bit tests against `la_target.isa.evolution`; they do not distinguish between explicitly requested and implied features unless callers also inspect `evolution_set` elsewhere.
- Generated constants such as `cpucfg_useful_idx` and `cpucfg_map` must stay synchronized with hardware documentation and option masks.

## Test/build signals
- Build correctness depends on generator output matching both hardware probing and frontend macro logic.
- Native probing and preprocessor tests together give the strongest end-to-end signal because they exercise both hardware-bit mapping and macro exposure.
