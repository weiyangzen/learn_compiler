# Research: sources/ccache/src/third_party/blake3/blake3/blake3_sse41_x86-64_windows_msvc.asm

## Purpose
This file is the MASM/MSVC-flavored Windows x86-64 SSE4.1 implementation of the same BLAKE3 primitives exposed by the GNU assembly variant. It supplies optimized assembly entry points for batched hashing, in-place compression, and XOF compression when the build uses the Microsoft assembler toolchain.

## Important APIs and Data Structures
- Public procedures:
  - `blake3_hash_many_sse41` / `_blake3_hash_many_sse41`
  - `blake3_compress_in_place_sse41` / `_blake3_compress_in_place_sse41`
  - `blake3_compress_xof_sse41` / `_blake3_compress_xof_sse41`
- Static constant tables in `_RDATA`:
  - `BLAKE3_IV`, `BLAKE3_IV_0` through `BLAKE3_IV_3`
  - `ADD0`, `ADD1`
  - `BLAKE3_BLOCK_LEN`
  - `ROT16`, `ROT8`
  - `CMP_MSB_MASK`
- The procedure bodies use:
  - Callee-saved XMM register spill slots on the stack.
  - Temporary stack buffers for message transposition and for packing counter/block-length/flags vectors during 2-lane and 1-lane remainder handling.
  - Named control-flow labels such as `outerloop4`, `innerloop4`, `final3blocks`, `final1block`, `roundloop2`, and `roundloop1`, which make the MASM variant easier to map than the numeric labels in the GNU file.

## Control Flow
`blake3_hash_many_sse41` starts with a full Windows x64 prologue, preserves nonvolatile state, initializes vectorized counters from the stack-passed counter and increment flag, and branches to `outerloop4` when `num_inputs >= 4`. The main path repeatedly loads four source pointers, transposes their 64-byte blocks into four-lane SIMD words, and executes the BLAKE3 mixing schedule across seven rounds. After each four-input batch it stores four 32-byte outputs, updates the vectorized counter state, advances input/output pointers, and loops until fewer than four inputs remain.

Remainders are handled explicitly. `final3blocks` checks for a 2-input tail and runs `innerloop2`/`roundloop2`, using two independent SIMD lanes and then merging updated counter state back into the saved vectors. `final1block` handles a single remaining input through `innerloop1`/`roundloop1`. `unwind` restores all saved registers and returns. Compared with the GNU file, the control flow is materially the same, but MASM symbolic labels make the fallback structure more obvious.

`blake3_compress_in_place_sse41` and `blake3_compress_xof_sse41` each allocate a smaller spill frame, load one chaining value and one 64-byte message block, assemble the block metadata vector from the byte-length, counter, and flags arguments, then iterate the seven-round compression schedule. The in-place variant writes back 32 bytes to the chaining-value buffer; the XOF variant emits 64 bytes to the stack-passed output pointer after combining the final state with the original chaining value.

## Dependencies
- Requires MASM/MSVC syntax and section directives such as `_TEXT SEGMENT` and `_RDATA SEGMENT READONLY`.
- Assumes the Windows x64 ABI, including shadow-space/stack argument positions and preservation of XMM6-XMM15.
- Requires SSE4.1-capable processors and compatible assembler support for instructions such as `pblendw`, `pinsrd`, `blendvps`, and `pshufb`.
- Depends on surrounding library code to dispatch to this object only on supported hardware and to keep behavior aligned with portable or alternate SIMD implementations.

## Integration Points
- This object is the MSVC toolchain companion to the GNU assembly backend, allowing the same BLAKE3 library to build on Windows regardless of assembler choice.
- The public procedure names match the expected backend interface for the BLAKE3 implementation embedded under `third_party/blake3`.
- `hash_many` is positioned for parallel leaf/chunk hashing in higher-level BLAKE3 tree processing.
- `compress_in_place` is the low-level compression primitive for chaining-value mutation.
- `compress_xof` is the low-level primitive for generating 64-byte extended output blocks.

## Risks
- Behavior must remain exactly synchronized with the GNU assembly file. Because these are separate handwritten sources, a bug fix or optimization applied to only one variant would create toolchain-dependent digest mismatches.
- Stack offset usage is dense and non-self-describing. Changes around argument order, spill layout, or saved vector locations are error-prone.
- The file has no internal assertions, comments, or debug scaffolding. Verification relies entirely on external tests.
- Instruction-set assumptions are hard requirements. Incorrect dispatch on non-SSE4.1 machines would fail at execution time.

## Test/Build Signals
- The file defines all three expected procedures plus their underscore aliases and terminates each with matching `ENDP`, which is a strong signal that it is intended for direct object-file linkage by MASM.
- `_RDATA` contains every constant referenced by the procedures, so the file appears self-contained from an assembly-symbol perspective.
- The existence of symbolic remainder labels (`final3blocks`, `final1block`, `unwind`) indicates deliberate handling for 4-way, 2-way, and 1-way hashing cases, which are important functional partitions to cover in external tests.
- Build success for this file depends on the Windows/MSVC assembly path being enabled elsewhere; runtime confidence depends on comparing its outputs against portable BLAKE3 vectors and against the GNU Windows assembly variant.
