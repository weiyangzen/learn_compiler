# Research: sources/ccache/src/ccache/storage/remote/filestorage.hpp

## Purpose
Declares the builtin `file:` remote storage implementation.

## Important APIs/data structures
The only public type is `storage::remote::FileStorage`, a `RemoteStorage` subclass overriding `create_backend`.

## Control flow
The header exposes a factory-only interface: callers select the scheme, then request a backend instance for a concrete URL and attribute vector.

## Dependencies
Depends on `remotestorage.hpp`, `cxxurl::Url`, and standard smart-pointer/vector types.

## Integration points
`storage.cpp` stores a shared `FileStorage` instance inside the builtin scheme map. All file-remote operations route through the backend produced by this factory.

## Risks
The narrow interface hides all configuration parsing in the implementation, so unsupported attributes are runtime concerns. Any change to the `RemoteStorage` backend contract affects this subclass.

## Test/build signals
The minimal declaration and factory pattern show this is a plug-in backend point rather than a standalone API surface. Build success mainly validates inheritance and scheme registration compatibility.
