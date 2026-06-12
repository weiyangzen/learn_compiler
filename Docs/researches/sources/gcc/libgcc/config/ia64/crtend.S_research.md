# Research: sources/gcc/libgcc/config/ia64/crtend.S

## Purpose
Implements the IA-64 crtend half of constructor/destructor list termination and the global constructor walker used during process startup.

## Important APIs/Data Structures
Defines `__CTOR_END__`, `__DTOR_END__`, and `__do_global_ctors_aux`. The key runtime structure is the reverse-scanned constructor list of IA-64 function descriptors.

## Control Flow
The file emits sentinel zero entries at the ends of `.ctors` and `.dtors`. When legacy `.init` startup is required, it appends a `.init` fragment that calls `__do_global_ctors_aux`. That routine starts at `__CTOR_END__ - 8`, walks constructor descriptors backward until it reaches the `-1` sentinel, loads each descriptor’s entry point and GP, and branches through the descriptor in order.

## Dependencies
Depends on `auto-host.h`, IA-64 function-descriptor calling conventions, and the constructor-list format expected by the linker and matching `crtbegin.S`.

## Integration Points
Integrates with executable and shared-object startup sequencing alongside `crtbegin.S`, `crti.S`, and `crtn.S`.

## Risks
The routine depends on correct descriptor ordering, sentinel placement, and GP restoration semantics. Any linker or ABI mismatch would cause skipped constructors or wrong call targets.

## Test/Build Signals
Build signals are whether the target uses init/fini arrays or legacy fragments. Runtime validation comes from global constructors executing exactly once and before user entry code.
