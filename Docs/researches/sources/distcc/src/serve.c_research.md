# Research: sources/distcc/src/serve.c

## Purpose
Implements the core distccd job-serving path: accept a validated request, materialize input files, sanitize and rewrite compiler arguments, spawn the compiler, and stream results back to the client.

## Important APIs/data structures
- `dcc_service_job()` is the external entry point for one client connection.
- `dcc_run_job()` performs almost all request parsing, compilation, and response emission.
- Compiler filtering helpers include `dcc_remap_compiler()`, `dcc_check_compiler_masq()`, and `dcc_check_compiler_whitelist()`.
- Server-side preprocessing support uses `make_temp_dir_and_chdir_for_cpp()` and `tweak_arguments_for_server()`.
- Logging is mirrored into a temporary stderr file via `dcc_add_log_to_file()` / `dcc_remove_log_to_file()`.

## Control flow
`dcc_service_job()` clears the job summary, checks client ACLs, optionally performs GSSAPI auth, and delegates to `dcc_run_job()`. `dcc_run_job()` creates temp paths, starts compiler-side logging, ignores `SIGPIPE`, corks the socket, reads the protocol header, derives protocol features, optionally builds a mirrored temp directory tree for server-side preprocessing, reads argv, scans and rewrites arguments, receives either a preprocessed source file or a multi-file include tree, validates the compiler command, rejects known-unsafe options such as `-fplugin=` and unresolvable `-specs=`, spawns the compiler, waits for completion, and sends `DONE`, status, stderr/stdout, object output, and possibly cleaned `.d` data. Cleanup restores the daemon cwd, records stats, appends the job summary, removes temp files, and frees all transient allocations.

## Dependencies
This file is a major integration hub: it uses RPC parsing, bulk file transfer, temp-file management, host/daemon options, argv manipulation, debug-info rewriting, stats accounting, logging, compiler spawning, and optional GSSAPI authentication.

## Integration points
It sits on the server request path behind socket acceptance in the daemon. The result protocol emitted here must match client expectations exactly. It also depends on command whitelist files (`DISTCC_CMDLIST`), daemon options like `opt_enable_tcp_insecure`, and the include-server/multi-file protocol.

## Risks
This file carries several security-sensitive edges. `srvrpc.c` already notes missing validation for remote file names, and `serve.c` adds compiler-path and flag filtering on top of that. Absolute-path rewriting for server-side preprocessing must stay aligned with debug-info cleanup and dotd rewriting. Error handling is broad and many helpers collapse diverse failures into generic exit codes, so regressions can be subtle.

## Test/build signals
Key signals are successful remote compiles in both client-preprocess and server-preprocess modes, correct whitelist enforcement, correct `.d` output rewriting, and stats/job-summary updates. This file is also where protocol mismatches, compiler launch failures, and client disconnects become visible in distccd logs.
