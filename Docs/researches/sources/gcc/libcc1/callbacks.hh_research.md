# Research: sources/gcc/libcc1/callbacks.hh

## Purpose
Declares the callback registry abstraction used by libcc1's RPC layer.

## Important APIs and Data Structures
- `typedef status callback_ftype (connection *)` defines the callback ABI.
- `class callbacks` exposes construction, destruction, `add_callback`, and `find_callback`.
- Internal storage is `htab_t m_registry`.

## Control Flow
As a header, it defines the object interface and ownership rules rather than executable control flow. Copy construction and assignment are deleted, so registry instances are intended to be uniquely owned.

## Dependencies
Depends on `status.hh`, forward declaration of `connection`, and GCC's `hashtab.h`.

## Integration Points
This header is part of libcc1's dispatch subsystem: transport code can store a `callbacks` instance and resolve named RPC methods without depending on concrete hashtable details.

## Risks
The API exposes raw function pointers and `const char *` names, so type safety and string lifetime guarantees remain with callers. There is no explicit remove/update API, which keeps the registry simple but inflexible.

## Test/Build Signals
Compilation of `callbacks.cc` and downstream RPC code is the main signal here. The deleted copy operations also protect against accidental shallow copies at compile time.
