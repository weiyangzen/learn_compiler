# Research: sources/ccache/test/storage/client/main.cpp

## Purpose
This program is a CLI probe and exerciser for ccache storage helpers. It lets tests ping a helper, inspect capabilities, and perform `exists/get/put/remove/stop` operations over the helper protocol.

## Important APIs/Data Structures
- `storage::remote::Client` is the primary dependency; the tool wraps its RPC-style methods.
- `cmd_exists`, `cmd_get`, `cmd_info`, `cmd_put`, `cmd_remove`, `cmd_stop`, and `cmd_ping` each return `tl::expected<int, std::string>`, using exit codes to distinguish success, not-found/no-op, and errors.
- `require_capability` checks advertised helper capabilities before issuing commands.
- `handle_command` dispatches by command string after validating capability requirements.
- Parsing utilities include `util::parse_base16`, `util::format_base16`, `util::read_file`, `util::write_file`, and `util::read_fd`.

## Control Flow
`main` handles help and arity checks, converts the IPC endpoint into a Unix socket path or Windows named pipe path, constructs a `Client` with fixed data and request timeouts, and connects. It then parses the command and remaining arguments, dispatches through `handle_command`, and prints either success-specific output or a single formatted error. Each command handler validates argument shape, decodes hex keys, calls the relevant `Client` method, and maps protocol results to exit codes and output streams.

## Dependencies
This file depends on ccache framework headers for remote storage, byte utilities, formatting, file IO, string joining, and `tl::expected`. On non-Windows builds it also uses `STDIN_FILENO` from `<unistd.h>`.

## Integration Points
The executable is built as `storage-test-client` and exported by `test/run` as `STORAGE_TEST_CLIENT`. Shell suites can use it to assert protocol behavior against `ccache-storage-test` or any compatible helper implementation.

## Risks
The tool is intentionally test-oriented and assumes a narrow command grammar. Exit code `2` is overloaded for negative-but-valid outcomes such as key missing or no overwrite, so callers must interpret it carefully. It also assumes keys are hex strings and that the helper’s capability advertisement is trustworthy.

## Test/Build Signals
This program is itself part of the storage test signal path. Successful compilation against `ccache_framework` and correct behavior against `ccache-storage-test` demonstrate that the remote client API and helper protocol remain aligned.
