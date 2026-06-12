# Research: sources/gcc/gcc/config/aarch64/aarch64-fusion-pairs.def

## Purpose
This definition file enumerates AArch64 instruction pairs that the backend treats as potentially fusible and provides baseline fusion masks shared across cores. It is a declarative input file rather than a standalone compilation unit.

## Important APIs/Data Structures
The file expects callers to predefine `AARCH64_FUSION_PAIR(name, internal_name)`. It then lists pairs such as `"mov+movk"`, `"adrp+add"`, `"movk+movk"`, `"adrp+ldr"`, `"cmp+branch"`, `"aes+aesmc"`, `"alu+branch"`, `"alu+cbz"`, `"addsub_2reg_const1"`, `"cmp+csel"`, and `"cmp+cset"`. After undefining the callback macro, it defines aggregate masks: `AARCH64_FUSE_BASE`, `AARCH64_FUSE_NEOVERSE_BASE`, and `AARCH64_FUSE_MOVK`.

## Control Flow
There is no runtime control flow here. Inclusion-time control depends on the surrounding macro definition. A consumer can use the list to generate enums, strings, option tables, or bitmasks. The trailing aggregate macros summarize always-on or family-level defaults.

## Dependencies
The file depends entirely on inclusion discipline: the includer must define `AARCH64_FUSION_PAIR` and must have the corresponding `AARCH64_FUSE_*` bit names available when evaluating the aggregate macros. It assumes the internal names map directly to those enum/bit identifiers.

## Integration Points
This `.def` file feeds AArch64 tuning and scheduling code that models instruction fusion support per microarchitecture. The JSON tuning schema also exposes a `fusible_ops` field, so this file and the JSON tuning path represent related feature-selection surfaces.

## Risks
The main risk is mismatch between the declarative list and the consumers that derive enums or masks from it. Because the file undefines `AARCH64_FUSION_PAIR` itself, include-order mistakes can produce confusing preprocessor failures or silently missing expansions.

## Test/Build Signals
Compilation of all includers is the main structural signal. Functional tests would inspect scheduling/tuning behavior or emitted fusion-option masks for cores using `AARCH64_FUSE_BASE`, `AARCH64_FUSE_NEOVERSE_BASE`, or `AARCH64_FUSE_MOVK`.
