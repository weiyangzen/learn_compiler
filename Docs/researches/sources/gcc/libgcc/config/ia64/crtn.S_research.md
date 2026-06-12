# Research: sources/gcc/libgcc/config/ia64/crtn.S

## Purpose
Provides the closing epilogue fragments for IA-64 `.init` and `.fini` sections, pairing with `crti.S` to make the concatenated startup and teardown functions return correctly.

## Important APIs/Data Structures
Uses the frame state saved by `crti.S`: restores `ar.pfs`, `b0`, and `r12`, then returns with `br.ret.sptk.many b0` for both `.init` and `.fini`.

## Control Flow
There is no branching beyond the final return. The file assumes previous startup fragments have left `r34`, `r33`, and `r35` holding the saved state established by `crti.S`, then emits the architectural restore-and-return sequence.

## Dependencies
Depends on IA-64 section concatenation semantics and on `crti.S` having created the expected frame and saved-register convention.

## Integration Points
Serves as the terminal piece of the crt startup sandwich for executable and shared-library init/fini code on IA-64.

## Risks
Its correctness is entirely relational: if anything in the middle of the `.init`/`.fini` chain clobbers the saved registers or if `crti.S` changes, returns from initialization or finalization can fail catastrophically.

## Test/Build Signals
Build signals are straightforward assembly and correct placement as the last init/fini fragment. Runtime validation is successful return from constructors and destructors without stack corruption.
