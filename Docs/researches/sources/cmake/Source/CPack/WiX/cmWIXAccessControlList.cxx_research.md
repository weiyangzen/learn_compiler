# Research: sources/cmake/Source/CPack/WiX/cmWIXAccessControlList.cxx

## Purpose
Translates `CPACK_WIX_ACL` installed-file properties into WiX `<Permission>` elements.

## Important APIs/Data Structures
- `Apply()` reads ACL entries from a `cmInstalledFile`.
- `CreatePermissionElement()` parses `user[@domain]=perm,perm,...` syntax.
- `IsBooleanAttribute()` validates WiX permission attribute names.
- `EmitBooleanAttribute()` writes `name="yes"` attributes onto the current writer element.

## Control Flow
Each ACL string is split around `=` into identity and permission lists, then optionally around `@` into user/domain. The writer opens a `Permission` element, emits identity attributes, then emits one `yes` attribute for each parsed permission token.

## Dependencies
Uses `cmInstalledFile` property access, `cmWIXSourceWriter` for XML emission, and `cmSystemTools`/string helpers for parsing and diagnostics.

## Integration Points
Called from `cmWIXFilesSourceWriter` when creating `<CreateFolder>` or `<File>` elements for installed entries carrying ACL metadata.

## Risks
Validation is shallow: unknown permissions are logged but still emitted because `EmitBooleanAttribute()` reports the error and then adds the attribute anyway. That can push malformed ACLs deeper into WiX processing.

## Test/Build Signals
Likely covered only through integration tests that attach `CPACK_WIX_ACL` properties to installed files and inspect generated XML or WiX validation output.
