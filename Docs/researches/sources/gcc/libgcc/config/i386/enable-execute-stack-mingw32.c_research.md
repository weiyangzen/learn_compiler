# Research: sources/gcc/libgcc/config/i386/enable-execute-stack-mingw32.c

## Purpose
Implements `__enable_execute_stack` for Windows by changing the protection of the memory region containing a supplied address so generated trampolines or nested-function code can execute.

## Important APIs/Data Structures
- `VirtualQuery` discovers the containing region.
- `VirtualProtect` switches the region to `PAGE_EXECUTE_READWRITE`.

## Control Flow
The function queries the region containing the supplied address, aborts on failure, and otherwise rewrites the protection of the whole region to executable and writable.

## Dependencies
Depends on Win32 virtual-memory APIs and the convention that callers pass an address in the region that needs execute permission.

## Integration Points
This is the runtime hook used by GCC features such as trampolines on PE targets where execute permission cannot be assumed.

## Risks
It weakens W^X protections by making an entire region RWX, so the security tradeoff is explicit and target-specific.

## Test/Build Signals
Build signal is successful linkage against Win32 memory APIs. Runtime signal is successful execution of generated trampoline code without access violations.
