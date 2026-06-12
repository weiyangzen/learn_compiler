# Research: sources/gcc/libffi/src/x86/sysv.S

## Purpose
This is the primary GNU-assembler implementation of the 32-bit x86 libffi backend. It provides the low-level call stub, closure entry points for several calling conventions, optional static trampoline code tables, and raw-closure entry points.

## Important APIs/data structures
- `ffi_call_i386`: fastcall-style internal call stub used by `x86/ffi.c`.
- Closure entries: `ffi_closure_i386`, `ffi_closure_STDCALL`, `ffi_closure_REGISTER`, `ffi_go_closure_EAX`, `ffi_go_closure_ECX`, and `ffi_go_closure_STDCALL`.
- Optional static-trampoline alternate entries: `ffi_closure_i386_alt`, `ffi_closure_REGISTER_alt`, and `ffi_closure_STDCALL_alt`.
- Optional raw closures: `ffi_closure_raw_SYSV` and `ffi_closure_raw_THISCALL`.
- Static trampoline table symbol `trampoline_code_table` when `FFI_EXEC_STATIC_TRAMP` is enabled.

## Control flow
`ffi_call_i386` stores the caller return address and frame pointer into the `call_frame`, switches `%esp` to the prepared outgoing argument stack, loads register arguments from the frame, calls the target, and dispatches through a jump table keyed by `frame->flags` to store the result into the provided buffer.

The closure entries spill incoming registers into a synthetic `closure_frame`, copy CIF/fun/user-data either from the trampoline payload or from Go closure structs, call `ffi_closure_inner`, and then jump through return-specific tables that restore the correct register or x87 state and, for stdcall-like conventions, pop the right amount of stack.

When static trampolines are enabled, the file also assembles a page-aligned `trampoline_code_table`. Each trampoline saves `%eax`, retrieves `data` and `code` through PC-relative loads from the adjacent parameter table mapped by `tramp.c`, and jumps to the patched target.

## Dependencies
- Built for non-MSVC 32-bit x86.
- Includes `<fficonfig.h>`, `<ffi.h>`, and `internal.h`.
- Paired tightly with `x86/ffi.c` and, for symbol portability, partly overlaps conceptually with `asmnames.h`.
- Uses optional CET support and ELF/Darwin PIC-specific assembler branches.

## Integration points
`x86/ffi.c` prepares `call_frame` and closure metadata that this file consumes verbatim. `internal.h` defines the return-table indices and trampoline sizes. If static trampolines are enabled, `tramp.c` maps this file's `trampoline_code_table` and uses it as the executable half of closure trampolines.

## Risks
This file is heavily macroized and conditionally assembled across PIC, CET, Darwin, Win32 name-mangling, and raw-API modes. Any drift from the C-side structure layouts or return-code constants would break calls or closures. The static trampoline section is especially fragile because code offsets must match the parameter-table geometry assumed by `tramp.c`.

## Test/build signals
Signals include successful assembly on GNU toolchains, correct unwind metadata on supported targets, and passing x86 call, closure, Go closure, raw closure, and static trampoline tests. The presence of compact-unwind and EH-frame sections also indicates this file is intended to participate cleanly in unwinding/debug flows.
