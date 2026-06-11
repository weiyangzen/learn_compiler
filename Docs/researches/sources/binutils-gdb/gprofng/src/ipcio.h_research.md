# Research: sources/binutils-gdb/gprofng/src/ipcio.h

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/src/ipcio.h`
- Purpose: public IPC interface definition shared between the dispatcher and wire-format code.
- Important symbols/config: buffer sizes, request/response status/type constants, protocol/version constants (`IPC_PROTOCOL_STR`, `IPC_VERSION_NUMBER`), `IPCrequestStatus`, `IPCTraceLevel`, and the `IPCrequest`, `IPCresponse`, `BufferPool` classes.
- Dependencies: `pthread.h`, `gp-defs.h`, `StringBuilder.h`; forward-declares `DbeThreadPool`.
- Integration role: defines the ABI contract inside the backend for how requests are buffered, how responses are framed, and what helper functions are available to command handlers.
- Risks: `BUFFER_SIZE_SMALL` and `BUFFER_SIZE_MEDIUM` are both `512`, so the naming does not distinguish capacity; `IPCrequest::rgetc()` is unchecked; `responseThreadPool` is declared `extern` but not shown in this subset.
- Study notes: protocol version is fixed at `38`; handshake support in `ipc.cc`/`ipcio.cc` uses this constant directly.
