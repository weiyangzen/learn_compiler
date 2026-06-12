# Research: sources/ccache/src/ccache/storage/remote/helper.hpp

## Purpose
Declares the helper-backed `RemoteStorage` implementation used for external storage daemons and direct `crsh:` endpoint connections.

## Important APIs/data structures
The key type is `storage::remote::Helper`, with two constructors: one for an executable-plus-temp-dir helper workflow and one special-case constructor for direct `crsh:` connections. It stores helper path, temp dir, and data/request/idle timeout configuration.

## Control flow
The public interface is factory-oriented: instantiate with helper policy, then call `create_backend` to get a URL-bound backend. The dual-constructor design reveals two runtime modes, spawned helper versus direct endpoint connection.

## Dependencies
Depends on `remotestorage.hpp`, chrono, filesystem, and standard containers.

## Integration points
This header is used by `storage.cpp` when selecting between builtin and helper-backed remote storage. The timeout fields align with the IPC protocol client and helper-spawn logic implemented in the `.cpp`.

## Risks
The API is small, but the object carries policy that materially changes runtime behavior. Choosing the wrong constructor would either skip spawning or try to spawn when only a direct endpoint exists.

## Test/build signals
The dedicated `crsh` constructor is a useful signal that helper-backed storage is a first-class deployment mode rather than just a fallback implementation detail.
