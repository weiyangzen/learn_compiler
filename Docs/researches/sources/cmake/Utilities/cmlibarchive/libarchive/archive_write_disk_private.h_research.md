# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_disk_private.h

## Purpose
This internal header exposes the minimal archive-write-disk ACL hook that other libarchive implementation files need. It exists to keep ACL-related internal declarations centralized without making them public API.

## Important APIs/Data Structures
- Forward declaration: `struct archive_write_disk;`
- Internal function declaration:
  `int archive_write_disk_set_acls(struct archive *, int, const char *, struct archive_acl *, __LA_MODE_T);`
- Included private types: `archive_platform_acl.h`, `archive_acl_private.h`, and `archive_entry.h`.

## Control Flow
There is no runtime control flow in this header. Its role is compile-time: it enforces that only libarchive internals include it via `#ifndef __LIBARCHIVE_BUILD` and provides the prototype needed by extraction code such as `archive_write_disk_posix.c`.

## Dependencies
- Requires the internal-build macro `__LIBARCHIVE_BUILD`.
- Pulls in ACL platform abstractions and private ACL structure definitions.
- Depends on `struct archive` and mode types defined in the broader libarchive headers.

## Integration Points
- Used by disk-write implementation files that need to apply ACLs after creating or fixing up filesystem objects.
- Connects platform-specific ACL support code with the archive-write-disk extraction path through a shared internal signature.

## Risks
- The header is intentionally private; accidental inclusion from non-libarchive code is blocked at compile time.
- Because it declares only one operation, mismatches between declaration and implementation would have immediate link-time or compile-time impact.
- Any signature change here forces coordinated changes across internal ACL callers and implementations.

## Test/Build Signals
- Build signal: compilation fails immediately if `__LIBARCHIVE_BUILD` is not defined, which is an intentional internal-API guard.
- Integration signal: successful builds of disk-write sources implicitly validate that the ACL function signature remains consistent across translation units.
