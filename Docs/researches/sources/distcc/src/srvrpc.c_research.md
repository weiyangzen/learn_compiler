# Research: sources/distcc/src/srvrpc.c

## Purpose
Adds server-specific RPC parsing on top of the generic token layer, especially for request headers, client working directories, and the multi-file upload format used for server-side preprocessing.

## Important APIs/data structures
- `dcc_r_request_header()` validates the initial `DIST` token and protocol version.
- `dcc_r_cwd()` reads the client’s `CDIR` working-directory token.
- `dcc_r_many_files()` receives a count of files/symlinks and materializes them under a server temp root.
- `prepend_dir_to_name()` rewrites absolute incoming paths into temp-root-relative server paths.

## Control flow
`dcc_r_request_header()` reads the version token and rejects versions newer than `DCC_VER_3`. `dcc_r_many_files()` reads `NFIL`, loops over each `NAME`, then branches on either `LINK` or `FILE`. Symlinks are recreated after ancestor-directory creation; regular files are delegated to `dcc_r_file()`. Every created path is registered with the cleanup system.

## Dependencies
Uses generic RPC helpers, bulk file reception APIs, cleanup/tempfile helpers, and global protocol/version definitions.

## Integration points
`serve.c` calls these functions when a client uses the server-side preprocessing protocol. The temp-root mapping here must line up with later debug-info and dependency-file rewriting.

## Risks
The file contains explicit `FIXME` comments for missing validation that incoming names start with `/` and do not contain `..`. That means path traversal rules are incomplete in this subset. Symlink targets with `..` are also tolerated because of include-server behavior, which is a deliberate but security-relevant compromise.

## Test/build signals
Successful handling of multi-file requests, correct reconstruction of include trees, and protocol-version rejection for unsupported peers are the main signals. Path sanitization gaps are a key review finding rather than a success signal.
