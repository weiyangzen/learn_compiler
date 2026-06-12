# Research: sources/gcc/libffi/src/xtensa/ffi.c

## Purpose
This file implements the Xtensa libffi backend in C. It classifies return conventions, marshals arguments into the register/stack layout expected by the Xtensa ABI, dispatches foreign calls through assembly, and prepares closure trampolines copied into executable memory.

## Important APIs/data structures
- `ffi_prep_cif_machdep`: computes Xtensa return flags and final argument byte count.
- `ffi_prep_args`: serializes arguments into the outgoing call frame.
- `ffi_call`: top-level call API using `ffi_call_SYSV`.
- `ffi_prep_closure_loc`: installs a copied trampoline and closure metadata.
- `ffi_closure_SYSV_inner`: reconstructs `avalue[]` and dispatches the user callback.
- Important constants from `xtensa/ffitarget.h`: `FFI_REGISTER_NARGS`, `FFI_REGISTER_ARGS_SPACE`, `XTENSA_STACK_ALIGNMENT`, and `FFI_TRAMPOLINE_SIZE`.

## Control flow
`ffi_prep_cif_machdep` maps the return type to a compact flag understood by assembly, with special treatment for struct returns larger than 16 bytes that must return indirectly through an added hidden pointer. It then rounds `cif->bytes` to include register-argument save space and stack alignment.

`ffi_prep_args` writes the hidden struct-return pointer when needed, then walks each argument, widening small integers, aligning 64-bit values and some structs, and copying by-value structs into either register-resident or stack-resident space depending on whether they fit entirely in the six register-argument words.

`ffi_call` allocates a temporary return buffer for register-returned structs to avoid alignment/copy hazards, calls `ffi_call_SYSV`, and copies the buffered result back to the user destination if needed. `ffi_prep_closure_loc` copies the assembled trampoline template, patches in `ffi_closure_SYSV`, flushes caches, and stores closure metadata. `ffi_closure_SYSV_inner` then reconstructs argument pointers from the mixed register/stack save area and handles indirect struct returns.

## Dependencies
- Includes `ffi.h` and `ffi_common.h`.
- Calls assembly helpers in `xtensa/sysv.S`: `ffi_call_SYSV`, `ffi_trampoline`, `ffi_cacheflush`, and `ffi_closure_SYSV`.
- Depends on `xtensa/ffitarget.h` for ABI constants and trampoline size.

## Integration points
This file is the C coordinator for the Xtensa backend. The assembly trampoline template is copied verbatim into `closure->tramp`, so its size and patch offset must remain synchronized with `xtensa/sysv.S`. The closure inner helper also depends on the exact save-area shape established by the trampoline assembly.

## Risks
The register/stack boundary for by-value structs is subtle, and the closure path explicitly notes that frame sizing must stay in sync with assembly comments. Cache flushing after patching a copied trampoline is another architecture-specific hazard: if omitted or wrong, closures can jump into stale code.

## Test/build signals
Signals include successful assembly/C linkage, cache-flush availability, and passing Xtensa call/closure tests, especially around struct returns larger and smaller than 16 bytes. The file's comments explicitly document synchronization points with the assembly trampoline, which are useful review targets.
