# Research: sources/binutils-gdb/gprofng/src/ipcio.cc

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/src/ipcio.cc`
- Purpose: IPC wire-format implementation for request decoding, response encoding, buffer pooling, handshake/ack/cancel handling, and request submission into the worker thread pool.
- Important symbols/config: low-level type tags `L_*`, globals `currentRequestID`, `currentChannelID`, `responseBufferPool`; `IPCrequest` read path, `IPCresponse` write path, `BufferPool`, `cancelNeeded()`, `readRequestHeader()`, `setProgress()`.
- Dependencies: `vec.h` for typed vectors, `util.h` for allocation/helpers, `DbeThread.h` for `DbeQueue`, `Experiment.h` for broader runtime types, plus globals defined in `ipc.cc`.
- Integration role: bridges stdin/stdout framed messages to in-memory request objects. `readRequestHeader()` performs immediate ACKs, handshake replies, and cancel bookkeeping before queuing normal work to `ipc_doWork`.
- Risks: decoding trusts protocol correctness and aborts on unexpected types; `readByte()`/hex framing is custom and fragile; static temporary globals (`iVal`, `sVal`, etc.) make read helpers non-reentrant; cancellation logic is channel-global rather than request-specific; response serialization is protected by a single global mutex, which avoids wire interleaving but serializes all writers.
- Study notes: arrays are encoded recursively using `Vector` runtime type information. `sendAVal()` depends on `VecType` specialization coverage, so adding new vector element types requires protocol updates here.
