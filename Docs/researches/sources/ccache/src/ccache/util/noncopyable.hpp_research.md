# Research: sources/ccache/src/ccache/util/noncopyable.hpp
## Purpose
`NonCopyable` is a minimal base class used to prevent accidental copying of ownership-bearing or synchronization-bearing utility types.

## Important APIs/Data Structures
It deletes the copy constructor and copy assignment operator while leaving a protected default constructor for derived classes.

## Control Flow
There is no runtime control flow. The entire effect is compile-time: derived classes become noncopyable unless they explicitly re-enable copying.

## Dependencies
The header is standalone and has no includes.

## Integration Points
It is inherited by `Fd`, `FileLock`, `FileStream`, `ThreadPool`, `LockFile`, `MemoryMap`, `LongLivedLockFileManager`, and transport clients in this subset.

## Risks
It only disables copying, not moving. Classes with subtle move semantics still need to implement those correctly themselves.

## Test/Build Signals
This file is validated through compilation of all derived types. There is no runtime behavior to test directly.
