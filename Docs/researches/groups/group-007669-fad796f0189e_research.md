## `sources/systemtap/testsuite/systemtap.examples/keyword-index.html`
- Purpose: static documentation/index page for `systemtap.examples`, organized by keyword rather than by directory; it advertises “systemtap version 5.5”.
- Important structure/configuration: HTML 4.01 Transitional, stylesheet `html/systemtap.css`, shared image assets, a top-level keyword summary with anchor counts, then repeated `<h3>` keyword anchors followed by `<ul>` entries linking to `.stp` scripts and companion `.txt` usage files.
- Dependencies: relative links to many example scripts, text files, CSS, and images; external links point at `sourceware.org/systemtap`.
- Integration role: acts as a generated or maintained catalog for the examples subtree, helping users and tests/docs consumers discover scripts by feature area such as `BPF`, `TRACEPOINT`, `PROMETHEUS`, `GURU`, etc.
- Risks: clearly hand-maintained or generated from external metadata, so counts/links/descriptions can drift; uses old HTML patterns (`<font>`, nested `<a>` tags, transitional doctype); any file rename in examples breaks navigation here.
- Study notes: the file is effectively a taxonomy of the examples suite. It also exposes which scripts are treated as “best” examples and which features SystemTap wants to showcase in tests/docs.

## `sources/systemtap/testsuite/systemtap.examples/process/proc_snoop_parser.xml`
- Purpose: XML trace-parser definition named `Proc_Snoop_Parser` for converting text output into structured columns.
- Important symbols/configuration: two `<InputLine>` patterns, one for a header line `TIMESTAMP PID TID EXECNAME ACTION`, and one data regex `*(\d*) *(\d*) *(\d*) *(\S*) *(.*)` that captures five fields; output columns are `Timestamp`, `PID`, `TID`, `Execname`, and `Action`.
- Dependencies: requires a consumer that understands `CustomTxtTraceDefinitionList` / `Definition` schema and its `InputData action="..."` conventions.
- Integration role: likely post-processes `proc_snoop`-style textual traces so they can be displayed or imported in a trace viewer with typed columns.
- Risks: `Execname` is parsed with `\S*`, so names containing spaces cannot be represented; regexes are permissive and whitespace-driven, so malformed lines may still match poorly; `TimeStampOutputFormat` is empty, so timestamp rendering is delegated or left default.
- Study notes: `Execname` is the only field using `action="2"` while others use `action="0"`, suggesting special handling by the downstream parser even though the meaning is not documented here.

## `sources/systemtap/testsuite/systemtap.exelib/pthreadprobes.c`
- Purpose: pthread behavior exerciser for SystemTap tests, covering mutexes, timed mutex lock, rwlocks, condition variables, timed condition wait, and broadcast wakeups.
- Important symbols/configuration: globals `mutex`, `count_mutex`, `rwlock`, `cond`, and `do_output`; helpers `output`, `thread_func`, `wrlock_thread`, `condvar_thread`, `condvar_wait_thread`; `-v` enables verbose progress prints.
- Dependencies: POSIX threads plus `time.h`, `unistd.h`, and `errno.h`; behavior depends on `CLOCK_REALTIME`, `ETIMEDOUT`, and pthread synchronization APIs.
- Integration role: supplies a deterministic-enough userspace target that triggers probeable libpthread events for the testsuite.
- Risks: the condition-variable section is intentionally rough and would be unsafe as production code: `cond` and `count_mutex` are reinitialized without visible destroy/unlock cleanup, some worker threads are not joined before reinitialization, and one rwlock write acquisition is never unlocked before thread exit. Coordination also relies on `sleep()`, so timing can be noisy.
- Study notes: this file is better read as a probe stimulus generator than as a correctness example for pthread usage.

## `sources/systemtap/testsuite/systemtap.exelib/uprobes_exe.c`
- Purpose: executable-side half of a uprobe/USDT test case.
- Important symbols/configuration: external `lib_main()`, volatile static `bar`, recursive `main_func(int foo)` marked `noinline`, empty `asm volatile` barrier to block optimization, and `STAP_PROBE1(test, main_count, foo)` to emit a statically defined probe.
- Dependencies: `sys/sdt.h` for USDT probe macros and the companion library implementation providing `lib_main`.
- Integration role: gives the testsuite an executable with a stable call pattern and an in-binary probe site, plus a transition into a shared-library probe path.
- Risks: recursion is controlled only by global state; not thread-safe; behavior is intentionally artificial and tuned for probe visibility rather than general reuse.
- Study notes: with `bar = 1` and `main_func(3)`, the test drives several recursive entries before falling into `lib_main()`, so probe consumers can observe repeated `main_count` firings in a predictable chain.

## `sources/systemtap/testsuite/systemtap.exelib/uprobes_lib.c`
- Purpose: library-side helper for the uprobe/USDT test case.
- Important symbols/configuration: volatile static `foo`, recursive `lib_func(int bar)` marked `noinline`, optimization barrier via empty asm, and `STAP_PROBE1(test, func_count, bar)` for the library probe; `lib_main()` seeds `foo` and starts the recursion.
- Dependencies: `sys/sdt.h`; intended to be linked with the executable test in `uprobes_exe.c`.
- Integration role: exposes a second probe site in a separate binary object so tests can verify library uprobes/USDT behavior in addition to executable-local probes.
- Risks: same artificial recursion/global-state pattern as the executable helper; designed for deterministic probe emission, not reusable library semantics.
- Study notes: together with `uprobes_exe.c`, this creates a two-stage test path: executable probe hits first, then library probe hits after `lib_main()` is invoked.

## `sources/systemtap/testsuite/systemtap.language_server/foo/bar/baz.c`
- Purpose: minimal C fixture file, likely for language-server pathing, symbol lookup, or parsing tests rather than runtime behavior.
- Important symbols/configuration: three top-level functions, `spam()`, `space()`, and `main()`, returning fixed constants or nothing.
- Dependencies: none; pure standalone C source with no includes.
- Integration role: provides a tiny file under a nested directory (`foo/bar/`) that is easy for indexing/navigation tests to target.
- Risks: `void main()` is non-standard C, so this is a poor compile-validity exemplar if strict toolchains are involved; formatting is intentionally minimal.
- Study notes: the distinct function names and simple bodies make this useful for “find symbol”, hover, or definition-location tests.

## `sources/systemtap/testsuite/systemtap.language_server/jsonrpc.py`
- Purpose: lightweight JSON-RPC 2.0 transport implementation using LSP-style framed messages (`Content-Length` headers plus JSON body).
- Important symbols/configuration: `JSONRPC2ProtocolError`; `ReadWriter` adapter that decodes/encodes UTF-8 around binary streams; `JSONRPC2Connection` with `_msg_buffer`, `_next_id`, `_receive`, `read_message`, `_send`, `write_response`, `write_error`, `send_request`, `send_notification`, and `send_request_batch`; helper `deque_find_and_pop`.
- Dependencies: `json`, `queue`, `threading`, and `collections.deque`; `logging` is imported but unused in this file.
- Integration role: core message transport for the `systemtap.language_server` subtree, handling request/response correlation by JSON-RPC `id` and buffering out-of-order messages.
- Risks: header parsing is strict but narrow: it effectively expects the first header to be `Content-Length` and does not robustly validate alternate header order; `_next_id`, `_send`, and buffered reads are not synchronized for multi-threaded callers; `send_request_batch()` spawns a background thread and explicitly warns that not exhausting the generator leaks that thread; JSON decode and UTF-8 errors bubble directly.
- Study notes: the buffering strategy is the key design point. `read_message(want=...)` keeps unmatched messages in `_msg_buffer`, which is how synchronous request helpers coexist with unrelated notifications or responses arriving out of order.
