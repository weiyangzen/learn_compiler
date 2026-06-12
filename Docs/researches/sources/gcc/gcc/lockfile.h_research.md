# Research: sources/gcc/gcc/lockfile.h

## Purpose
`lockfile.h` declares a lightweight C++ wrapper for file-based inter-process locking. It packages the lock filename and descriptor state behind a small class API.

## Important APIs/data structures
- `class lockfile` stores `std::string filename` and `int fd`.
- Constructors:
  default constructor initializes `fd` to `-1`;
  filename constructor sets the target path;
  copy constructor copies only the filename by delegating to the filename constructor.
- Methods:
  `lock_write()`, `try_lock_write()`, `lock_read()`, `unlock()`, `locked()`, and static `lockfile_supported()`.
- Assignment operator takes by value and tries to transfer state after unlocking the current object.

## Control flow
This header only declares behavior, but it encodes ownership assumptions: callers construct a `lockfile`, optionally copy or assign it, acquire one of the lock types, then call `unlock()`. The class is stateful around `fd`, with `locked()` intended to report whether a lock is currently held.

## Dependencies
- Depends on `std::string` being available through surrounding GCC include conventions.
- Implemented by `lockfile.cc`.

## Integration points
- Designed as a simple utility class for GCC subsystems that need file locking without shelling out.
- The copy/assignment design suggests an attempt at value-like behavior, although the descriptor state model is fragile.

## Risks
- The `locked()` implementation returns `fd < 0`, which contradicts the method comment and typical descriptor-state semantics.
- The class lacks RAII cleanup; there is no destructor to guarantee unlock on scope exit.
- Copy/assignment semantics are unusual for a lock-owning type and can easily confuse ownership expectations.
- Because filename-only copies are allowed, two objects can name the same lock while not sharing descriptor state.

## Test/build signals
- Header-level correctness depends on matching implementation semantics in `lockfile.cc`.
- Unit/concurrency tests are important here because interface comments and state predicates already appear mismatched.
- Compiler diagnostics may catch missing includes or move/copy issues, but not logical lock-state errors.
