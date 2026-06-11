## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-completion.py`
Python-side command-completion fixture for GDB commands. It registers multiple `gdb.Command` subclasses to exercise completion modes from constructor-time `gdb.COMPLETE_FILENAME`, dynamic `complete()` returns of `None`, completion constants, explicit candidate lists, and exception paths (`CompleteBrkCharException`, `CompleteRaiseException`); risk/study point is that behavior depends on GDB’s distinction between break-character probing (`word is None`) and normal completion calls.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-connection.c`
Minimal inferior that just returns `0`. Its role is to provide a stable executable for Python connection-related tests with essentially no runtime variability; there are no dependencies beyond the C runtime, so any observed behavior should come from GDB-side Python APIs, not the program.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-corefile.c`
Core-dump generator for corefile API tests. `main` calls `abort()` from `<stdlib.h>`, so test success depends on environment settings like core-size limits and platform core-dump support rather than program logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-corefile.py`
Corefile-focused GDB Python script that adds custom commands for mapped-file display, build-id comparison, main-executable validation, and event capture. Key symbols are `Mapping`, `info_proc_mappings`, `ShowBuildIds`, `CheckMainExec`, and the `events` prefix/subcommands; dependencies are `gdb`, `pathlib`, `gdb.selected_inferior().corefile`, `mapped_files()`, objfiles, styles, and `gdb.events.{corefile_changed,exited}`. Risks/study notes: output is pointer-size sensitive, path equality is normalized via `Path.resolve()`, and correctness assumes a core file is already loaded and build IDs are present.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-disasm.c`
Tiny disassembly target with a dedicated breakpoint location inside `test()` using inline `asm("nop")`. It exists to give the Python disassembler hooks predictable instructions and a known PC; architecture-specific encoding of `nop` is the main portability factor.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-disasm.py`
Large disassembler API exerciser for `gdb.disassembler`. It defines wrappers, many `Disassembler` subclasses, `TestDisassembler` gating on global `current_pc`, result/part constructors, invalid-return and exception cases, `AnalyzingDisassembler` for two-pass read-memory rewriting, and helpers like `remove_all_python_disassemblers`/`add_global_disassembler`. Dependencies are deep on `gdb.disassembler` objects (`DisassembleInfo`, `DisassemblerResult`, part styles, builtin disassembler, architecture registry); major study points are lifecycle invalidation of `DisassembleInfo`, strict buffer-length/type rules for `read_memory`, and the distinction between returning `None`, bad objects, or raising `gdb.GdbError`/`MemoryError`/`RuntimeError`.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-error.py`
Very small command-registration/error fixture. `ClassName` is a prefix `gdb.Command` whose `invoke` body references `print` without calling it, so the file mainly checks sourcing/registration and command metadata rather than meaningful command execution.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-event-load.c`
Shared-library load/unload driver for event tests. It conditionally uses `dlopen`/`dlclose` or Windows `LoadLibrary`/`FreeLibrary`, with `libname` meant to be patched by the `.exp`; risks are platform loader differences and lack of error checking on the handle.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-event-load.py`
Free-objfile event hook. It connects `free_objfile_handler` to `gdb.events.free_objfile` and stores `event.objfile.username` into global `freed_objfile`; the visible dependency is on GDB assigning `username` on the objfile before the free event fires.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-events-shlib.c`
Single-symbol shared-library companion for event tests. `do_nothing()` is the exported hook used by other inferiors to trigger object-file load behavior with minimal execution noise.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-events.c`
General event-test inferior that hits breakpoints, loops, and forks. Important symbols are `first`, `second`, `do_nothing`, and `fork`; integration role is to trigger stop, continue, exit, inferior-call, and object-file related Python events with some process/thread complexity.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-events.py`
Event-registration script covering many GDB Python event classes. It defines handlers for stop/signal/breakpoint/exit/continue/new-objfile/clear-objfiles/inferior-call/register-changed/memory-changed and command entry points `test-events`, `test-objfile-events`, and `test-exiting-event`; study notes are the use of `hasattr(event, "exit_code")` for cross-version compatibility and the explicit error-in-handler path for `gdb_exiting`.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-evthreads.c`
Threaded signal/breakpoint sequencing target. It creates nested threads where `thread3` raises `SIGUSR1`, and joins are arranged to reduce event-order races; test sensitivity is still high because scheduling and signal delivery timing remain platform dependent.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-exec-file.c`
Minimal executable-file test target. It only returns `0`, so any Python-side exec-file behavior under test is isolated from inferior logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-explore.c`
C data-model fixture for exploration APIs. It defines nested structs, unions, typedefs, arrays, pointers, and initialized locals in `main`, giving GDB Python code a rich object graph to inspect; the break is at program end after values are populated.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-explore.cc`
C++ exploration fixture focused on inheritance, references, typedefs, and local state. `A`/`B`, `int_ptr`, reference locals, and a virtual destructor setup provide material for type/value exploration; ABI details like vptr layout are compiler dependent but not directly manipulated here.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint-deletion.c`
Simple loop/subroutine inferior for finish-breakpoint deletion behavior. `main` calls `subroutine` five times, providing repeated return points so Python-created finish breakpoints can be installed and retired across multiple invocations.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint-deletion.py`
Finish-breakpoint chaining test. `MyBreakpoint` on `"subroutine"` creates a `MyFinishBreakpoint` each stop, and the finish breakpoint only stops when `return_value == 4`; study note is that deletion/cleanup semantics are the real subject, not the printed output.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint-inline.c`
Inline-frame finish-breakpoint target. `foo` and `bar` are forced inline while `baz` is `noinline`; `global_var` is used as filler to preserve code shape, and comments mark the intended finish site and final breakpoint. Risk: optimizer decisions still matter despite attributes.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint-inline.py`
Minimal finish-breakpoint class for inline-frame tests. `MyFinishBreakpoint.stop` prints the captured `return_value` and always stops, so the interesting behavior is whether GDB can place/trigger it correctly in inline contexts.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint-tailcall.c`
Tail-call finish-breakpoint target compiled with optimization assumptions. `tailcall_function` should tail-call `normal_function`, with `noinline`/`noclone` plus comments documenting that the test becomes meaningless if the compiler does not actually emit a tail call.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint-tailcall.py`
Same pattern as the inline variant but aimed at tail-call returns. `MyFinishBreakpoint` only reports `return_value`; the risk is entirely in target code generation rather than script complexity.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint.c`
Broad finish-breakpoint target covering ordinary returns, inlined calls, loops, `setjmp`/`longjmp`, and `exec`/`exit` paths. Important symbols are `increase*`, `test*`, `call_longjmp*`, and `test_exec_exit`; integration role is to exercise both successful finish stops and out-of-scope/non-returning scenarios.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint.py`
Rich finish-breakpoint test script. It defines `MyFinishBreakpoint`, `TestBreakpoint`/`TestFinishBreakpoint`, `TestExplicitBreakpoint`, and `SimpleFinishBreakpoint`, checking stop filtering, `return_value`, stack commands (`gdb.execute("where 1")`), explicit frame binding, and `out_of_scope` callbacks. Risks/study notes: constructor calls can raise `ValueError`, and behavior differs when the target frame exits via abnormal control flow.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint2.cc`
C++ exception-focused finish-breakpoint target. It throws heap-allocated `int` pointers both directly and through a wrapper function, with comments marking where the finish breakpoint is set and where exception flow resumes; this is aimed at testing finish breakpoints when normal returns are bypassed by throws.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-finish-breakpoint2.py`
Exception-path finish-breakpoint script. `ExceptionFinishBreakpoint` is internal and silent, prints whether it stopped, and defines `out_of_scope` for the case where the frame never finishes normally because an exception unwinds past it.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-format-address.c`
Address-formatting fixture compiled multiple times with `FUNCTION_NAME` macro substitution. The core purpose is stable code layout with differing symbol names so Python `gdb.format_address` output can be compared across objects/symbol identities.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-format-string.c`
Large value-formatting fixture containing structs, unions, enums, strings including embedded NULs, repeated arrays, symbol pointers, function pointers, and optional C++ classes with virtual methods/static members. It exists to drive Python-side string/value formatting and pretty-printing edge cases across many type categories.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-format-string.py`
Pretty-printer script for the `point` type that also records `gdb.print_options()` into `saved_options`. `PointPrinter.to_string` returns `"No Data"` under summary mode or a full coordinate string otherwise; study note is that this explicitly verifies print-option propagation into Python printers.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-frame-args.c`
Frame-argument display fixture. It builds nested structs `s`/`ss`, initializes them, and calls `foo(42, ss)` with a breakpoint in `foo`, giving GDB a concrete composite-by-value argument list to render.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-frame-args.py`
Combines pretty printers with a pass-through frame filter. `pp_s`, `pp_ss`, regex-based `lookup_function`, and `BasicFrameFilter` target how frame arguments are rendered when printers and filters are both active; dependency is on `gdb.frame_filters` and `gdb.pretty_printers`.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-frame-inline.c`
Inline-frame stepping fixture. `f` is always_inline and contains the breakpoint, while `g` is `noinline`; comments explain the deliberate stub line to avoid racey step-into expectations. This is about frame visibility and PC mapping for inlined functions.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-frame.c`
Basic stack/block-scope fixture with nested lexical scopes that shadow `i` and `f`. `f1`/`f2` create a simple call stack, while `block()` gives GDB symbol/block APIs multiple bindings at the same names.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-framefilter-addr.c`
Simple three-frame call chain ending at `func3` with a breakpoint. It supplies predictable stack depth for frame-filter tests that manipulate displayed function/address data.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-framefilter-addr.py`
Frame decorator regression test where `function()` returns a raw PC address instead of a name. `Function_Returns_Address` plus `Frame_Filter` check that GDB’s frame-filter machinery handles non-string function designators without crashing; compatibility code handles Python 2/3 iterator differences.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-framefilter-gdb.py`
Registers progspace- and objfile-scoped frame filters with different priorities and enabled states. `FrameObjFile` and `FrameObjFile2` are simple pass-through filters used to test listing, precedence, and scoping rather than frame transformation logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-framefilter-invalidarg-gdb.py`
Same structural setup as `py-framefilter-gdb.py`, likely used by a different driver path that validates argument handling around progspace/objfile filter administration. The file itself only installs two scoped pass-through filters.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-framefilter-invalidarg.py`
Global frame-filter test that reverses function names and, for `end_func`, appends the value of local `str`. `Reverse_Function` and `FrameFilter` rely on `FrameDecorator.function()` and `inferior_frame().read_var`; risk is that this intentionally produces odd names to stress command argument parsing and display code.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-framefilter-mi.c`
Deep call-stack and locals fixture for MI frame-filter tests. It creates recursive `funca`/`funcb` activity, heap allocations via `malloc`, nested scopes in `end_func`, and a backtrace endpoint comment; it gives MI variable/frame display plenty of material.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-framefilter.c`
Similar to the MI variant but uses `alloca` and includes extra locals/“elided frame” data in `func2`. It is tailored for frame-filter features like frame elision and custom argument/local presentation while keeping stack-allocated objects alive in-frame.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-framefilter.py`
Comprehensive frame-filter testbed. It includes decorators for reversed names, dummy synthetic frames, elision (`ElidingFrameDecorator`, `ElidingIterator`, `FrameElider`), and injected errors (`ErrorInName`, `ErrorFilter`), plus an overflow-regression address mask. Key study points are filter priority, elided-frame iteration contracts, and how GDB surfaces decorator exceptions.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-inferior-leak.c`
Minimal inferior for leak detection. It has no runtime complexity; the paired Python file drives the allocation/deallocation behavior being checked.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-inferior-leak.py`
Leak detector around `gdb.Inferior` objects using helper module `gdb_leak_detector`. It disables `.pyc` writes, hooks `gdb.events.new_inferior`, allocates via `add-inferior`, parses command output with regex, then removes the inferior; main risk is dependence on exact command output format.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-inferior.c`
General inferior-memory/thread fixture. It provides searchable integer buffers of multiple widths, a heap buffer initialized in `init_bufs`, a stack string in `f2`, and a `pthread_barrier`-based multi-thread test in `test_threads`; this supports many inferior/memory/thread Python APIs.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-infthread.c`
Minimal threaded/inferior-stack target with only `f1`/`f2` call structure. It exists to back Python inferior-thread APIs without extra state.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-label-symbol-value.c`
Label-symbol fixture. `main` uses `goto some_label`, giving GDB a concrete code label symbol/value to inspect; `global_var` and `get_value` just drive execution to the label path.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-lazy-string.c`
String fixture for lazy-string APIs. It declares pointer, array, typedef-based pointer, null pointer, and a non-string integer so Python tests can distinguish true strings from lookalikes and null cases.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-linetable-empty.c`
Source/linetable edge-case target with an inline assembly global label in `main`. The point is to create symbol information without rich line-table content, stressing APIs that traverse or list source lines.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-linetable.S`
Hand-written assembly plus DWARF sections modeling `py-linetable.c`. It exposes precise `.loc`, `debug_info`, `debug_abbrev`, and `debug_aranges` content for linetable/symtab tests; the ABI/tooling relevance is high because this bypasses compiler DWARF generation and directly tests GDB’s consumer behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-linetable.c`
C source counterpart for linetable tests, with `foo`, K&R-style `bar`, and a loop in `main`. It gives source/line APIs varied constructs, including implicit-int era syntax that may provoke different debug-info treatment.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-mi-cmd.py`
MI-command API exerciser. `pycmd1`, `pycmd2`, `pycmd3`, `no_invoke`, `free_invoke`, `run_exception_tests`, and `run_execute_mi_tests` cover many return shapes, invalid keys, redefinition/redirection, missing `invoke`, and `gdb.execute_mi` round-tripping. Risks/study notes: MI serialization constraints are the point, including denatured exceptions and acceptance/rejection of dict keys.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-mi-events-gdb.py`
Tests event-handler output capture while MI is active. Stop/continue handlers save `gdb.execute("info break", False, True)` into globals instead of printing directly, checking that to-string redirection behaves correctly under MI UI output.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-mi-events.c`
Simple looping inferior for MI event tests. It just increments `i` in a loop, giving stable stop/continue state with no complex control flow.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-mi-objfile-gdb.py`
UI-output redirection regression script. It intentionally nests `gdb.execute(..., to_string=True)` with a parameter change (`set width 101`) and then runs `list -q main`, testing console-stream behavior while MI is current UI output.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-mi-objfile.c`
Minimal objfile/UI-output test target returning `0`. The paired Python script is the substantive part.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-mi-var-info-path-expression.c`
Cons-cell style data fixture for MI varobj path-expression tests. It defines tagged union-like `struct cons` nodes with both atom and slot interpretations; the `nil` macro and populated linked shape give pretty printers nested paths to expose.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-mi-var-info-path-expression.py`
Pretty printer for `struct cons *` values. `cons_pp` uses `to_string` and `children` to expose either `nil`, atom, or `car`/`cdr`, and it trims `gdb.pretty_printers` before appending its lookup; study note is that child naming directly shapes MI path expressions.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-missing-debug.c`
Minimal executable for missing-debug handler tests. It contributes only an objfile with no runtime logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-missing-debug.py`
Missing-debug handler test harness using `gdb.missing_debug.MissingDebugHandler`. It defines configurable `handler`, `exception_handler`, `log_handler`, `Mode`, and `register`; the key behaviors are returning `None`/`True`/`False`/path strings, renaming files when asked, counting calls, and logging handler order. Risks: file operations mutate test fixtures, and semantics depend on GDB’s handler chaining.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-missing-objfile-lib.c`
Shared-library side of missing-objfile tests. It defines `struct lib_type`, `global_lib_var`, and `foo()`, making the library identifiable both by symbols and, likely, build-id.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-missing-objfile.c`
Executable side of missing-objfile/core tests. It references `foo()`, touches `global_exec_var`, and aborts in `dump_core()` to generate a core where executable and library objfiles can be considered missing and restored.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-missing-objfile.py`
Missing-objfile handler harness using `gdb.missing_objfile.MissingObjfileHandler`. It validates argument types, records last build-id/filename, supports handler return modes, copies `.dwp` sidecars when present, and logs handler invocation order. Study notes: this exercises progspace/build-id resolution, and copy-vs-string-return semantics are central.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-nested-maps.c`
Nested map-like data fixture. It defines flat `map_t` and nested `map_map_t` structures with manual heap allocation and fixed-size backing arrays, plus `show_header` flags reserved for pretty-printer control.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-nested-maps.py`
Pretty printers for map-like display hints. `pp_map` and `pp_map_map` yield alternating key/value children and declare `display_hint() == "map"`, with separate lookup paths for stripped structs and typedefs; study point is how nested map printers compose.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-objfile-script-gdb.py`
Progspace-scoped pretty-printer registration script for `struct ss`. It appends `lookup_function` to `gdb.current_progspace().pretty_printers`, making registration scope itself the test subject.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-objfile-script.c`
Small struct fixture for object-file script autoloading. `struct ss` is initialized in `main`, giving the autoloaded printer a known target value.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-objfile.c`
Simple objfile-symbol fixture. It exports `global_var`, keeps `static_var` alive with `used`, and has a local `some_var`; this supports Python objfile/global/static symbol enumeration tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-pending-frame-level.c`
Call-chain fixture for pending-frame unwinder level tests. `f3 -> f2 -> f1 -> f0` gives multiple stack levels with a breakpoint in `f0`; `noinline` helps preserve distinct frames.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-pending-frame-level.py`
Unwinder that never claims frames but prints each `pending_frame.level()` with function name. It uses architecture register descriptors to read `pc`, `gdb.block_for_pc` to resolve the function, and registers globally; the core study point is the visibility/meaning of pending-frame levels during unwinder sniffing.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-post-event.py`
Tiny `gdb.post_event` test. It schedules `Event`, which prints `"Line"` ten times, so the file checks deferred callback execution rather than debugger state integration.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-pp-cast.c`
Pretty-printer cast fixture with typedef `pp_int` embedded in `struct container`. `break_function()` provides a stable stop, and the test is about printers preserving or reapplying typedef identity via casts.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-pp-cast.py`
Regexp pretty-printer collection for `pp_int`. `PpIntPrinter.to_string` explicitly casts `self.val` back to `self.val.type` before integer conversion, so the study point is cast behavior within printer implementations and typedef-sensitive display.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-pp-integral.c`
Integral-typedef pretty-printer fixture. `time_t current_time` is populated and passed through `tick_tock`, giving a named typedef value in scope.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-pp-integral.py`
Simple global pretty-printer hook for `time_t`. `TimePrinter` formats seconds with `asctime(gmtime(...))`; dependency is on `val.type.name == "time_t"`, so stripped/basic type handling is intentionally minimal.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-pp-maint.c`
Maintenance pretty-printer fixture with flag enum values deliberately declared out of order, plus structs `s`/`ss` and `function_lookup_test`. It is designed for printer registration/maintenance commands and enumeration-flag formatting.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-pp-maint.py`
Registers both function-based and collection-based pretty printers. `lookup_function_lookup_test`, `pp_s`, `pp_ss`, and `gdb.printing.FlagEnumerationPrinter("enum flag_enum")` together test basic-type lookup, lambdas as factories, pointer/value consistency checks, and flag-enum formatting. Risk/study note: `pp_s` raises if `b` does not point at `a`, so the inferior layout matters.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-pp-re-notag.c`
Another `time_t` typedef fixture, mirroring the integral case. It exists specifically for regexp printer matching when there is no struct/union tag involved.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-pp-re-notag.py`
Regexp collection pretty-printer for untagged `time_t`. It tests name-based regexp matching in the printer framework rather than ad hoc lookup hooks.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-pp-registration.c`
Small fixture for pretty-printer registration/replace behavior. It provides `function_lookup_test` and `struct s` instances so different printer collections can be swapped and observed.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-pp-registration.py`
Defines two printer collections with the same collection name (`"pp-test"`) but different output classes (`pp_s1` vs `pp_s2`), plus a function-based printer. It is explicitly about `register_pretty_printer(..., replace=...)` behavior rather than printer complexity.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-prettyprint-stub-2.cc`
Out-of-line implementation of `S` constructor/destructor for stub pretty-print tests. Splitting implementation across translation units helps produce realistic C++ object/layout metadata.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-prettyprint-stub.cc`
Driver program for stub printer tests. It defines `S2` holding an `S` and a `long`, then instantiates both at the breakpoint so printers can inspect class layout in a nontrivial object graph.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-prettyprint-stub.h`
Header declaring polymorphic-ish `struct S` with virtual destructor and member `m_i`. ABI relevance is high because the paired printer assumes `m_i` sits after a vtable pointer-sized slot.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-prettyprint-stub.py`
Pretty printer that manually decodes `S` layout. `SPrinter.to_string` uses `gdb.lookup_type("char").pointer()` and `int` pointer arithmetic to skip the vtable pointer and read `m_i`; major risk is ABI dependence on object layout and vptr position.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-prettyprint.c`
Large all-purpose pretty-print fixture with structs, arrays, nested containers, lazy strings, null strings, C++ inheritance/virtual bases, references, typedef chains, and helper functions/breakpoints. It is the primary data generator for broad printer behavior, MI printing, and edge cases like embedded NULs and returned substructures.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-prettyprint.py`
Comprehensive pretty-printer suite. It covers raw value returns (`string_print`), container children/display hints, exception-raising iterators, lazy strings, display-hint failure, child lists, returned `gdb.Value` from `to_string`, typedef-specific printers, and enable/disable toggling for lookup hooks. Dependencies are broad on `gdb.Value`, `lazy_string`, `parse_and_eval`, display-hint contracts, and regex-based type matching; risks are intentional exception paths and printer recursion/value-conversion subtleties.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-progspace-events.c`
Fork-based progspace event target. `create_child()` forks, parent and child each execute distinct functions with `breakpt()` calls, and the parent waits; this gives GDB progspace creation/free transitions tied to multi-process execution.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-progspace-events.py`
Simple listeners for `gdb.events.new_progspace` and `free_progspace`. It prints the `progspace` object string, so the file is about event emission/order and basic event payload access.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-progspace.c`
Minimal progspace test executable returning `0`. It isolates progspace API behavior from inferior complexity.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-prompt.c`
Long-sleep attach target. It loops with `sleep(1)` for about two minutes so GDB can attach and test prompt/interpreter interactions against a live inferior; timing makes it inherently slower/more environment sensitive.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-rbreak-func2.c`
Companion translation unit for regex-breakpoint tests. It exports `efunc1`/`efunc2`/`efunc3`, giving multi-file symbol sets for `rbreak` matching behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-rbreak.c`
Main regex-breakpoint fixture with `func1`..`func6`, `outside_scope`, and a `main` that calls them all. It supplies diverse symbol names and one clear early breakpoint comment to test `rbreak` discovery and filtering.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-read-memory-leak.c`
Memory-read leak fixture exposing a static 4096-byte object `x` and pointer `px`. There is no runtime work; the paired Python file repeatedly reads memory to check Python object lifetime/leaks.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-read-memory-leak.py`
Leak detector for inferior memory buffers. It uses `gdb_leak_detector`, disables bytecode generation, reads 4096 bytes from `px` via `Inferior.read_memory`, and drops the reference in `deallocate`; the test surface is Python/GDB memoryview lifetime management.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-record-btrace-threads.c`
Branch-trace thread fixture with barriers coordinating two threads. Breakpoint comments `bp1` and `bp2` mark distinct trace positions; this supports Python interaction with per-thread branch tracing under synchronized execution.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-record-btrace.c`
Single-thread branch-trace fixture. It repeatedly calls `function`, then `outer`/`inner`, providing enough control flow to populate a btrace log with loops and nested calls.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-record-full.c`
Full-record target structurally identical to the btrace variant. Its role is to back a different recorder backend while keeping inferior behavior constant for comparison.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-recurse-unwind.c`
Simple call chain `aaa -> bbb -> ccc` inside a loop for recursive-unwinder tests. It just provides stack structure; recursion detection logic lives entirely in the paired Python unwinder.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-recurse-unwind.py`
Unwinder that never claims frames but intentionally calls back into GDB (`read_register`, `parse_and_eval`) while sniffing to detect recursive re-entry. `TestUnwinder` tracks `recurse_level`, configurable `test` modes, and a call count; the main study point is guarding against unwinder recursion triggered by symbol/register evaluation.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-rvalue-ref-value-cc.cc`
C++ rvalue-reference value fixture. It creates `int&&`, pointer rvalue refs, and `B&&` where `B` inherits from `A` and overloads `operator+`; this supports Python value/type handling of rvalue references and base/member access.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-section-script.c`
Autoload-script section test with explicit `.debug_gdb_scripts` emission via inline assembly. It embeds both repeated Python-file entries and repeated inline-script text entries using `SECTION_SCRIPT_ID_*` macros from `gdb/section-scripts.h`, then defines `struct ss` for the loaded printer. ABI/tooling relevance is high because the test validates section format, deduplication, and autoload behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-section-script.py`
Progspace pretty-printer script meant to be autoloaded from `.debug_gdb_scripts`. It registers `pp_ss` for `ss`, so the real integration role is verifying that section-based autoload runs this file once and in the correct scope.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-selected-context.c`
Thread-selection event fixture. It creates one worker thread that hits `thread_breakpt`, joins it, then returns at a second breakpoint, producing context changes across thread and frame selections.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-selected-context.py`
Selected-context event listener and registration command. `gdb_selected_context_handler` prints inferior/thread/frame info or raises `gdb.GdbError` when `event_throws_error` is set; study points are event payload typing and handler-failure behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-send-packet.c`
Remote-packet test inferior with a writable `global_var` and a trivial `breakpt()`. It provides a concrete memory location for `X` packet writes and a synchronization breakpoint.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-send-packet.py`
Remote target packet API test suite. It uses `gdb.RemoteTargetConnection.send_packet` to fetch thread XML, auxv bytes, and write `global_var` via `X` packets; helpers include `get_thread_list_str`, `bytes_to_string`, `check_global_var`, and `xpacket_header`. Risks/study notes: this intentionally bypasses higher-level APIs, depends on remote protocol support, and distinguishes Unicode-string packet payload failures from raw `bytes` success.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-shared-sl.c`
Shared-library side of shared-library Python tests. It exports `func1` and `func2` with trivial bodies, giving the main executable simple imported symbols.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-shared.c`
Executable that calls `func1` and `func2` from the shared library and stops at the end. Its role is to drive shared-library load/symbol resolution scenarios for Python-side introspection.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-source-styling-2.c`
Source-listing styling fixture with C++ `try`/`catch` syntax near the marked line. It exists to test styled source rendering for language constructs rather than debugger state.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-source-styling.c`
Source-listing styling/encoding fixture. The critical detail is the intentionally non-UTF-8 character in the string literal, testing Python/GDB source retrieval and styling when the source cannot be decoded with default assumptions.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-strfns.c`
String/buffer comparison fixture. It defines equal/unequal string literals and binary buffers, then passes them through `func`/`bfunc` with marked breakpoints, supporting Python tests of string helper functions on textual vs binary data.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-symbol-2.c`
Second translation unit for symbol lookup tests. It defines a file-static `rr` and `function_in_other_file`, enabling cross-file and static-vs-global symbol resolution checks.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-symbol-3.c`
Third translation unit adding a global `rr`. Comment notes it is used to ensure `lookup_static_symbols` does not mistakenly find globals, making symbol class separation the key test point.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-symbol.c`
Main symbol/block test fixture with globals, statics, a block-local in `func`, optional C++ class/namespace symbols, and optional cross-file calls via `USE_TWO_FILES`. It supplies varied symbol scopes, line markers, and type kinds for Python symbol APIs.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-symtab-source-lines.c`
Compact source file for symtab `source_lines()` tests. Marked locations A/B/C give stable anchors for partial and full file extraction, and the code includes both functions and a struct definition.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-symtab-source-lines.py`
Adds commands `py-list` and `py-list-unstyled` that use `gdb.current_progspace().find_pc_line(pc).symtab.source_lines(...)`. It exercises ranged retrieval, missing-file handling, and styled vs unstyled line rendering via `gdb.Style("line-number")`.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-sync-interp.c`
Attach/stack-depth target for synchronous interpreter tests. It nests `foo3 -> foo2 -> foo1 -> sleep(100)`, giving GDB time to attach and a stable multi-frame stack to inspect.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-template.cc`
Tiny C++ template-instantiation fixture. `Foo<TYPE> foo` uses a macro-substituted template parameter, giving Python type APIs a simple named template instance to inspect.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-thread-exited.c`
Thread-exit ordering fixture. Two child threads exit in a controlled order using a barrier and `pthread_join`, so Python `thread_exited` events can be checked deterministically, with the main thread’s exit as a third event.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-thread-exited.py`
Thread-exited event listener. It records the first, second, and third observed `gdb.ThreadExitedEvent` summaries into globals and asserts inheritance from `gdb.ThreadEvent`; study note is that it assumes event order established by the C barrier logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-thrhandle.c`
Thread-handle fixture with real and bogus `pthread_t` values. Barriers ensure deterministic creation order and simultaneous activity, while `thrs` includes zeroed and `0xaa`-filled fake handles to test GDB Python thread-handle interpretation robustness.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-type.c`
Broad type-system fixture for Python type APIs. It includes structs, anonymous unions, typedefs, enums, signedness variants, C++ methods/static methods/inheritance/template non-type arguments, arrays, and locals at the breakpoint; ABI/study relevance is high because it spans many type codes and method forms.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-typeprint.cc`
C++ type-printer target with `basic_string`, template `templ<T>`, and unrelated `Other`. It provides concrete tagged types for Python type-printer recognition and template pretty naming.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-typeprint.py`
Registers two Python type printers. `StringTypePrinter` installs into `gdb.type_printers`, while `OtherTypePrinter` is registered via `gdb.types.register_type_printer` on the first objfile; this tests both global and objfile-scoped type-printer mechanisms.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind-inline.c`
Inline-call target for unwinder tests. `foo()` is always_inline and calls `bar()`, with `global_var` and `ans` providing enough execution to materialize inline frames for Python unwinder sniffing.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind-inline.py`
Dummy unwinder that reads every register from `pending_frame.architecture().register_names()` and never claims the frame. It tests that Python unwinder sniffing works across inline frames and that register reads/casts do not explode unexpectedly.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind-maint.c`
Minimal target for unwinder maintenance/registration tests. It just returns a local `i`, giving a live inferior where registered unwinders can be listed/invoked.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind-maint.py`
Tests unwinder registration semantics. It registers a global unwinder, verifies duplicate registration raises `RuntimeError` when `replace=False`, then replaces it and adds a progspace-scoped unwinder; the emphasis is administration behavior, not unwinding logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind-user-regs.c`
Call-chain target for user-register unwinder tests. `bar()` calls `foo()` where the breakpoint sits, providing a frame that the Python unwinder can choose to claim and populate saved registers for.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind-user-regs.py`
Two unwinders that claim the `bar` frame and add saved `pc`/`sp` registers using either register descriptors or string names. `FrameId`, `TestUnwinder`, and `pending_frame.create_unwind_info` are central; study point is the supported forms for `add_saved_register`.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind.c`
Deliberately frame-corrupting target for unwinder tests. `corrupt_frame_outer/inner` temporarily overwrite saved frame pointers using `__builtin_frame_address(0)` and restore them just before the breakpoint, so GDB needs custom unwinding knowledge to recover the backtrace. Risks: highly ABI-specific assumptions about frame layout and compiler behavior are explicit in comments.
