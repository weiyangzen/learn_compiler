# Research: sources/gcc/gcc/config/loongarch/loongarch-evol-attr.def

## Purpose
This generated definition file enumerates LoongArch ISA-evolution boolean attributes. It is a declarative source used by macro-driven code generation to keep option metadata, feature bits, architecture-version introduction points, and priority values aligned.

## Important APIs/data structures
- Repeated `LARCH_ATTR_BOOL(...)` invocations with arguments:
  - user-facing feature name
  - GCC option enum (for example `OPT_mfrecipe`)
  - option-mask bit (for example `OPTION_MASK_ISA_FRECIPE`)
  - feature enum token (for example `FEAT_FRECIPE`)
  - minimum architecture version token (for example `ARCH_LA64V1_1`)
  - priority token (for example `LA_PRIO_FRECIPE`)
- The file defines `LARCH_ATTR_BOOL` to an empty macro if the includer does not provide one, which makes it safe as an include template.

## Control flow
There is no runtime control flow. The file is intended to be included multiple times with different definitions of `LARCH_ATTR_BOOL`, allowing other source files to generate tables, enums, or option-processing logic from the same feature list.

## Dependencies
- Generated from `isa-evolution.in` by `genstr`, so its contents are not hand-maintained here.
- Consumes option and architecture tokens that must exist in the surrounding LoongArch option/evolution code.

## Integration points
- Provides the single feature list for evolution-aware option plumbing in the LoongArch port.
- Keeps the association between command-line options, feature masks, architecture-version introduction, and internal priority values synchronized across includers.
- Complements `loongarch-evolution.h/.cc`, which expose runtime arrays for a subset of the same feature information.

## Risks
- Because it is generated, local manual edits would be lost; consumers must update the generator input instead.
- The include-template style means misuse is easy: an includer that defines `LARCH_ATTR_BOOL` with the wrong parameter interpretation can silently generate inconsistent metadata.
- The file currently lists only six features. Any future feature additions must keep generator output synchronized with runtime arrays elsewhere.

## Test/build signals
- Build-time generation is the main signal: `genstr` must regenerate this file correctly from `isa-evolution.in`.
- Option-processing or macro-generation tests that exercise `mfrecipe`, `mdiv32`, `mlam-bh`, `mlamcas`, `mscq`, or `mld-seq-sa` indirectly validate the mapping entries.
