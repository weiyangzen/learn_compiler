# Research: sources/gcc/gcc/config/csky/csky_isa.h

## Purpose

`csky_isa.h` turns the declarative ISA inventory from `csky_isa.def` into the concrete enum and helper macros used by the C-SKY backend. It is the thin bridge between the feature definitions in the `.def` file and runtime/backend code that needs stable integer indices for ISA capability bitmaps.

## Important APIs and Data Structures

The core artifacts defined here are:

- `CSKY_ISA_FEATURE_DEFINE(x)` and `CSKY_ISA_FEATURE_GET(x)`: token-building helper macros used to form enum constants like `isa_bit_div` or `isa_bit_fpv3_df`.
- `enum csky_isa_feature`: an ordered list of all ISA feature bits, beginning with `isa_bit_none`, followed by one entry per `CSKY_ISA(...)` record in `csky_isa.def`, and ending with `isa_bit_max`.
- `CSKY_ISA_FEAT(x)` and `CSKY_ISA_FEAT_NONE`: convenience macros for composing comma-separated feature lists inside table-definition files such as `csky_cores.def`.

The header also defines `CSKY_ISA_MACRO` if it was not supplied by the includer, which ensures the composed architecture/FPU macros in `csky_isa.def` are normally available.

## Control Flow

The control flow is preprocessor-based:

1. Provide default `CSKY_ISA_MACRO` enablement if absent.
2. Define token-pasting helpers for enum names.
3. Start `enum csky_isa_feature` with `isa_bit_none`.
4. Redefine `CSKY_ISA(IDENT, DESC)` so including `csky_isa.def` emits one enum constant per feature identifier.
5. Append `isa_bit_max`.
6. Define composition helpers `CSKY_ISA_FEAT` and `CSKY_ISA_FEAT_NONE`.

That means inclusion of `csky_isa.def` serves two roles at once:

- it emits primitive enum constants through the temporary `CSKY_ISA` definition
- it also, because `CSKY_ISA_MACRO` is enabled, makes the composed macros from `csky_isa.def` available to later includes and consumers

## Dependencies

- The header depends directly on `csky_isa.def`.
- It assumes downstream code will use the resulting enum values as indices into feature arrays or bitmaps; `csky.cc` does this with `csky_arch_isa_features[]` and `sbitmap` instances.
- `csky_cores.def` depends on `CSKY_ISA_FEAT` and `CSKY_ISA_FEAT_NONE` when assembling architecture/core/FPU feature lists.

## Integration Points

- `csky.h` includes this header so target macros can test runtime ISA support with `CSKY_ISA_FEATURE(...)`.
- `csky.cc` allocates arrays and bitmaps sized by `CSKY_ISA_FEATURE_GET(max)` and populates them according to selected CPU/arch/FPU settings.
- `csky_cores.def` relies on the composed feature macros that become visible because this header enables `CSKY_ISA_MACRO`.
- Any machine-description predicate or backend helper referring to identifiers like `fpv2_sf`, `dsp`, or `2E3` ultimately depends on the enum constants created here.

## Risks

- Enum order is source-order-dependent on `csky_isa.def`, so reordering feature records changes every numeric index.
- The token-building scheme is simple and pervasive; if identifiers in `csky_isa.def` stop being valid token fragments, enum generation breaks.
- Because this header implicitly enables composed macros, changes to the include contract can ripple into `csky_cores.def` and other consumers unexpectedly.
- Array-size calculations based on `CSKY_ISA_FEATURE_GET(max)` are only safe if every consumer agrees on the exact generated enum.

## Test/Build Signals

- The clearest build signal is successful compilation of files that size arrays or initialize tables with `CSKY_ISA_FEATURE_GET(max)`, especially `csky.cc`.
- Feature-sensitive option handling and instruction-selection tests indirectly validate that enum indices line up with the correct runtime bits.
- Regeneration stability matters: if `csky_isa.def` changes ordering or identifiers, backend table initializers and ISA bitmap logic should be revalidated together.
