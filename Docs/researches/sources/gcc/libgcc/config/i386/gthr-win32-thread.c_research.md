# Research: sources/gcc/libgcc/config/i386/gthr-win32-thread.c

## Purpose
Implements Win32 thread creation, join, and self-identification for GCC's gthread backend using real thread handles stored in TLS-backed descriptors.

## Important APIs/Data Structures
- A thread descriptor records the start function, argument, and stable thread handle.
- One TLS key lazily stores or retrieves the descriptor for each running thread.
- Public APIs implement create, join, and self.

## Control Flow
Thread creation allocates a descriptor, starts a suspended Win32 thread running a wrapper, resumes it, and returns the real handle. The wrapper installs the descriptor in TLS, runs the user function, and exits with its return value as the thread exit code. `self` lazily duplicates the current pseudo-handle into a real handle and caches it in TLS.

## Dependencies
Depends on Win32 thread APIs plus the TLS and once primitives exposed by the rest of the Win32 backend.

## Integration Points
This is the out-of-line execution layer behind `std::thread` support when the Win32 gthread backend is active.

## Risks
Handle lifetime and duplicate-handle semantics are the main subtlety; equality has to be defined carefully so multiple libgcc instances still agree about thread identity.

## Test/Build Signals
Build signal is one-copy linkage of these out-of-line thread routines. Runtime signal is thread create/join/self/equality coverage.
