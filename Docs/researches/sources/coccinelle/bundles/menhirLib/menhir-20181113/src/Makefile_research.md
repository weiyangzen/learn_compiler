# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Makefile

## Purpose
Defines Menhir's development and bootstrap build workflow for this source tree.

## Important APIs/data structures
There are no code APIs, but the file organizes targets such as `everyday`, `bootstrap`, `stage1`, `stage2`, `stage3`, `update`, `strip`, `sdk`, and `clean`. Variables include `TARGET`, `OCAMLBUILD`, `BASEFLAGS`, `FLAGS`, and optional `MENHIRLIBCMXS`/`MENHIRSDK`.

## Control flow
`everyday` performs a lightweight correctness build. `bootstrap` chains stage1 through stage3. `stage1` builds Menhir with `ocamlyacc`; `stage2` rebuilds using the freshly built Menhir in `--table --strict --fixed-exception` mode; `stage3` regenerates parser files and diffs them against stage2 to prove a fixed point. `update` refreshes `parserMessages.messages`; `sdk` builds `menhirSdk`; `clean` removes build directories.

## Dependencies
Requires GNU make, `ocamlbuild`, optionally native/byte OCaml toolchains, and the Menhir grammar/files expected by the build rules.

## Integration points
This is the main build/test signal for the whole Menhir source subset. The bootstrap stages validate not just compilation but parser self-hosting stability.

## Risks
The workflow assumes the surrounding source tree layout and ocamlbuild tags. Stage3's fixed-point check is authoritative but can be expensive. Environment-specific paths and tool availability can block builds.

## Test/build signals
This file is itself the strongest build signal source in the subset: successful stage1/stage2 compile the code, and stage3 checks parser regeneration determinism.
