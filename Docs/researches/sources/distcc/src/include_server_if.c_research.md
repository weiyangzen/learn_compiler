# Research: sources/distcc/src/include_server_if.c

## Purpose
- Bridges distcc to an include server by sending argv/cwd context, receiving a file list, mapping synthetic names back to original filenames, and printing categorized include information.

## Important APIs/Data Structures
- Public functions are `dcc_talk_to_include_server`, `dcc_get_original_fname`, and `dcc_approximate_includes`.
- Internal helpers `dcc_categorize_file`, `dcc_count_slashes`, and `dcc_count_leading_dotdots` classify returned paths for presentation.
- Uses `struct dcc_hostdef`, `struct sockaddr_un`, and argv vector utilities.

## Control Flow
- `dcc_talk_to_include_server` reads the server port from the environment, connects over a Unix-domain socket, transmits cwd and argv, receives a list of files, and closes the socket.
- `dcc_get_original_fname` strips include-server suffix encodings to reconstruct the underlying source/header name.
- `dcc_approximate_includes` enforces that server-side preprocessing is in use, requests the file list, then categorizes and prints each returned path.
- `dcc_categorize_file` handles symlink and directory heuristics to decide how each entry should be presented.

## Dependencies
- Depends on `include_server_if.h`, `hosts.h`, `filename.c` helpers, and unlisted RPC/client transport helpers.
- Uses Unix sockets, TCP headers, and filesystem queries.

## Integration Points
- Fits into pump/include-server workflows where distcc wants to minimize transferred headers or expose approximate include sets.
- The output path categorization is a user-facing integration point for diagnostics or tooling.

## Risks
- Tight coupling to environment variables and include-server filename encoding makes the interface brittle.
- Path heuristics around symlinks and `../` prefixes are approximate by design and may misclassify edge cases.
- Failure modes depend on several unlisted transport helpers, so recovery semantics are only partly visible here.

## Test/Build Signals
- Mixes IPC, filename rewriting, and user-visible output, so integration tests are more valuable than isolated unit tests.
- The standalone logic suggests this module was built for an optional feature path rather than the minimal distcc core.
