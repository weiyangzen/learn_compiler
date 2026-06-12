# Research: sources/cmake/Utilities/cmcurl/lib/vssh/vssh.h

## Purpose

This header declares the small backend-neutral helper surface for cmcurl's virtual SSH layer. It exposes path-resolution and range-parsing helpers used by both SSH implementations without pulling the rest of the SSH backend internals into unrelated code.

## Important APIs and Data Structures

- `Curl_getworkingpath(struct Curl_easy *data, const char *homedir, char **path)` resolves the effective remote path for the current request.
- `Curl_get_pathname(const char **cpp, char **path, const char *homedir)` parses a single pathname token from quote-command text.
- `Curl_ssh_range(struct Curl_easy *data, const char *range, curl_off_t filesize, curl_off_t *startp, curl_off_t *sizep)` parses and validates byte-range requests for SSH downloads.
- The header intentionally defines no structs of its own; it relies on forward access to libcurl internal types through `urldata.h` when `USE_SSH` is enabled.

## Control Flow

1. The header includes `curl_setup.h` unconditionally.
2. Under `USE_SSH`, it includes `urldata.h` and exposes the three helper declarations.
3. In non-SSH builds, no declarations are emitted, keeping unrelated build targets free of SSH-only dependencies.

## Dependencies

- Depends on `curl_setup.h` and, when enabled, `urldata.h`.
- Compile-time gated by `USE_SSH`, matching the backend-neutral helper implementations in `vssh.c`.
- Serves as a thin companion to `vssh.c` and `ssh.h`.

## Integration Points

- Included by both `libssh.c` and `libssh2.c` so they can reuse common path and range logic.
- Acts as the public declaration point for helper functions implemented in `vssh.c`, keeping backend files from duplicating parsing logic.
- Its `USE_SSH` guard aligns it with the rest of the SSH feature boundary in cmcurl.

## Risks

- The interface is intentionally tiny, so any semantic change in one helper has broad impact across both SSH backends.
- Because the header does not document behavior inline, callers depend on implicit conventions from `vssh.c`, especially around `/~/` path handling and quote parsing.
- If a future backend needs additional shared helpers, this thin header may grow quickly and become a second contract surface that must stay synchronized with `vssh.c`.

## Test and Build Signals

- The `USE_SSH` preprocessor guard is the main build signal: only SSH-enabled builds can reference these helpers.
- The presence of only three declarations is itself a design signal that parsing and path normalization are deliberately centralized.
- Successful compilation of both SSH backends against this header confirms that common helper signatures remain stable across backend implementations.
