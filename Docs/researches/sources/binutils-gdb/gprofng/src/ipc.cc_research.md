# Research: sources/binutils-gdb/gprofng/src/ipc.cc

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/src/ipc.cc`
- Purpose: top-level IPC server loop and request dispatcher for `gprofng`’s analyzer backend. It reads decoded request names from `IPCrequest`, routes them through a very large string-command switch, and writes typed responses via `ipcio.cc`.
- Important symbols/config: global IPC state (`ipc_flags`, `ipc_trace_level`, `ipc_protocol`, `ipc_single_threaded_mode`, `ipcThreadPool`), cancellation globals (`cancellableChannelID`, `cancelRequestedChannelID`), crash state (`fatalError*`), logging helpers, `check_env_args()`, `print_ipc_protocol_confirmation()`, `ipc_mainLoop()`, `ipc_doWork()`, `table_name()`.
- Dependencies: heavily coupled to `ipcio.h` wire helpers (`readInt`, `writeArray`, `writeResponseGeneric`, `setProgress`), session/view globals (`dbeSession`, `theApplication`, `theDbeApplication`), and a very broad `dbe*` API surface from profiling/session code.
- Integration role: this is the command surface exposed to the GUI/front-end. It maps protocol command strings like `getFiles`, `setCurMetricsV2`, `getTLData`, `QUIT` to backend operations, including progress reporting and cancellation hooks.
- Risks: signal handlers call non-async-signal-safe work (`system`, `mkdir`, `creat`, `snprintf`, `wait`, heap free); `fatalErrorCounter` is unsynchronized; `currentRequestID/currentChannelID` are globals updated per worker and can race in multithreaded mode; ownership is inconsistent (`free`, `delete`, `destroy` vary per returned vector type); the dispatcher is monolithic and stringly typed, making protocol drift and missing cleanup easy.
- Study notes: cancellation is intentionally partial and channel-based; some commands mark `setCancelImmediate()` for fast abort. Several commands still hardcode view `0`, showing old single-view assumptions inside newer `V2` APIs.
