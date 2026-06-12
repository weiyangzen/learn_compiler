# Chunk Research: chunk_6a5a86945f3d_0001

Source path: `sources/llvm-project/lldb/source/Target/Process.cpp`
Line range: 1-7080

## Scope

This chunk covers almost all of LLDB's generic `lldb_private::Process` implementation through the start of core-file memory range selection. It includes process settings, plugin selection, process lifecycle, public/private state propagation, stop-event handling, thread-list synchronization, breakpoint-site management, memory read/write helpers, launch/attach/connect/detach/destroy flows, the private state thread, process stdio handling, expression/thread-plan execution, structured-data routing, memory tagging wrappers, and the beginning of `SaveCoreOptions` helper logic. The file continues past this chunk, so final core-save range calculation and tail accessors are unresolved here.

## APIs And Entry Points

- Settings/property APIs are implemented by `ProcessOptionValueProperties`, `ProcessExperimentalProperties`, and `ProcessProperties`. They expose process settings such as memory cache behavior, Python OS plugin path, dynamic-value/expression controls, shared-library stop policy, detach behavior, stop-on-exec, delayed breakpoints, utility expression and interrupt timeouts, OS plugin thread reporting, follow-fork mode, and memory-cache change tracking.
- `Process::FindPlugin` locates a process plugin through `PluginManager`, checks `CanDebug`, and assigns a monotonically increasing process unique id.
- Constructors initialize the process as a `Broadcaster`, configure event names, private-state broadcasters/listeners, run-lock state holders, thread lists, queues, stdio communications, memory caches, delayed runtime/plugin state, and target/platform-derived cache line size. `Finalize` and the destructor tear down dynamic/runtime/plugin state, thread lists, queues, memory caches, notifications, and event queues.
- Event APIs include `GetNextEvent`, `WaitForProcessToStop`, `HandleProcessStateChangedEvent`, `HijackProcessEvents`, `RestoreProcessEvents`, `GetStateChangedEvents`, `PeekAtStateChangedEvents`, `GetStateChangedEventsPrivate`, and `GetEventsPrivate`.
- Lifecycle APIs include `Launch`, `LaunchPrivate`, `LoadCore`, `Attach`, `CompleteAttach`, `ConnectRemote`, `Resume`, `ResumeSynchronous`, `PrivateResume`, `Halt`, `StopForDestroyOrDetach`, `Detach`, `Destroy`, `DestroyImpl`, and `Signal`.
- Thread/queue APIs include `UpdateThreadListIfNeeded`, `UpdateThreadList`, `FindThreadPlans`, `PruneThreadPlans*`, `DumpThreadPlans*`, `UpdateQueueListIfNeeded`, `CreateOSPluginThread`, index-id assignment, `GetThreadStatus`, and `Flush`.
- Breakpoint-site APIs include delayed breakpoint queuing/flushing, create/remove breakpoint sites, enable/disable software breakpoints, breakpoint opcode elision from reads, and wrappers by site id.
- Memory APIs include cached and uncached reads, range reads, memory search, C string and integer/pointer reads, memory writes with software-breakpoint preservation, scalar/object writes, allocation/deallocation, JIT capability probing, memory-region enumeration, memory tagging wrappers, and module loading from memory.
- Runtime/plugin APIs include lazy loading of ABI, dynamic loader, JIT loaders, system runtime, OS plugin, language runtimes, instrumentation runtimes, memory history, structured-data plugins, load-image utility functions, and tracing support stubs.
- Expression execution is centered on `Process::RunThreadPlan`, with helper types/functions `RestorePlanState`, `GetOneThreadExpressionTimeout`, `GetExpressionTimeout`, and `HandleStoppedEvent`. `CallVoidArgVoidPtrReturn` builds a `ThreadPlanCallFunction` and runs it through this machinery.

## Control Flow

- Process creation flows from constructors through listener setup and target/platform defaults. Plugin creation flows through `FindPlugin`, which either honors an explicit plugin name or scans registered process plugins.
- Public waiting (`WaitForProcessToStop`) consumes process events, delegates rendering and selected-thread updates to `HandleProcessStateChangedEvent`, and returns only for terminal or non-restarted stopped states. Stopped/crashed/suspended events choose a selected thread by preferring stop infos that should select, with plan-complete stops preferred.
- Private state changes are set via `SetPrivateState`, which updates private run-lock state, bumps stop ids on stops, clears memory cache, records natural stop events when appropriate, and broadcasts private state events. `ProcessEventData::DoOnRemoval` later updates public state, runs `WillPublicStop`, stop actions, and target stop hooks.
- `ShouldBroadcastEvent` is the main state-filtering gate. It handles stdio teardown for terminal states, coalesces duplicate running events, asks thread lists whether runs/stops should report, refreshes state after stops, marks restarted events, and may call `PrivateResume` to auto-continue.
- The private state thread (`RunPrivateStateThread`) multiplexes control events and private process events. Interrupts during attach are forwarded to `HaltPrivate`; interrupts while running cause `HaltPrivate` and mark the next stopped event as interrupted. Valid private state events are passed into `HandlePrivateEvent`, which decides whether to broadcast externally and manages process IO handler push/pop.
- Launch/attach/connect flows all reset ABI/dynamic-loader/JIT/system-runtime/OS state and target loaded sections before calling plugin virtuals. Successful launch waits for an initial private stop, calls `DidLaunch`, initializes loader/runtime plugins, loads OS plugin if needed, and updates signal filtering. Attach uses `AttachCompletionHandler` as a `NextEventAction` to suppress attach stops, handle expected exec counts, and call `CompleteAttach`.
- Resume takes the public run lock, then `PrivateResume` runs automatic signal filtering, clears stale crash info for natural resumes, calls `WillResume`, asks `ThreadList::WillResume` for direction, runs pre-resume callbacks, bumps resume id, flushes delayed breakpoints, calls `DoResume`, then `DidResume` and `ThreadList::DidResume`.
- Detach/destroy may halt first, discard thread plans, disable/flushed breakpoint sites, call plugin virtuals, stop private state thread, disconnect stdio, cancel process input reader, rebroadcast consumed exit events, and force the public run lock to stopped.
- `RunThreadPlan` serializes expression execution with `m_run_thread_plan_lock`, validates plan/process/thread context, temporarily changes plan visibility/control flags, queues the plan, hijacks process events, resumes and waits for running/stopped events, handles one-thread timeout fallback to all-threads execution, handles fork/vfork/vforkdone stops, halts on timeout or interrupt, optionally starts an override private state thread if invoked on the private state thread, restores selected thread/frame/context, unwinds/discards plans according to options, and rebroadcasts terminal events such as process exit.
- Memory reads are ABI-fixed, optionally served by `m_memory_cache`, and have software breakpoint opcodes replaced with saved original bytes. Writes flush the cache, bump memory ids when needed, and split writes around software breakpoints so overlapping bytes update saved opcode buffers rather than overwriting traps in inferior memory.

## State And Data

- Core process state is split across public/private state in `m_current_private_state_thread_sp`, run locks, `m_last_broadcast_state`, `m_force_next_event_delivery`, `m_resume_requested`, `m_interrupt_tid`, `m_finalizing`, `m_destructing`, and `m_destroy_in_process`.
- Target/process identity uses `m_target_wp`, `m_pid` from the class hierarchy, `m_process_unique_id`, exit status/string guarded by `m_exit_status_mutex`, and telemetry dispatch in `SetExitStatus`.
- Thread state is held in `m_thread_list_real`, user-visible `m_thread_list`, `m_thread_plans`, `m_extended_thread_list`, thread index-id map/counter, queue list/stop id, and stop/resume counters in `m_mod_id`.
- Runtime/plugin state includes `m_abi_sp`, `m_os_up`, `m_system_runtime_up`, `m_dyld_up`, `m_jit_loaders_up`, `m_language_runtimes` guarded by `m_language_runtimes_mutex`, `m_instrumentation_runtimes`, `m_dynamic_checkers_up`, `m_structured_data_plugin_map`, and load-image utility function once-state.
- Breakpoint state includes `m_breakpoint_site_list`, delayed breakpoint map guarded by `m_delayed_breakpoints_mutex`, and breakpoint-site physical state (`m_enabled`, saved opcode bytes, trap bytes, software/hardware type).
- Memory state includes `m_memory_cache`, `m_allocated_memory_cache`, `m_can_jit`, address masks for code/data/highmem, resolved indirect-function address cache, invalid memory ranges, image tokens, and optional architecture-provided memory tag manager.
- IO and async data state includes `m_stdio_communication`, `m_stdio_communication_mutex`, `m_process_input_reader` guarded by `m_process_input_reader_mutex`, `m_stdout_data`, `m_stderr_data`, `m_profile_data` guarded by `m_profile_data_comm_mutex`, and `m_iohandler_sync`.
- `ProcessEventData` stores a weak process reference, event state, restarted/interrupted flags, restart reasons, and an update-state counter that distinguishes private removal, primary public listener removal, and later pending-listener forwarding.

## Dependencies

- The implementation is tightly integrated with LLDB core classes: `Target`, `Debugger`, `Listener`, `Broadcaster`, `Event`, `Thread`, `ThreadList`, `ThreadPlan`, `ThreadPlanCallFunction`, `ThreadPlanBase`, `StopInfo`, `StackFrame`, `RegisterContext`, `Module`, `ObjectFile`, `Platform`, `OperatingSystem`, `DynamicLoader`, `JITLoaderList`, `SystemRuntime`, `LanguageRuntime`, `InstrumentationRuntime`, `MemoryHistory`, `StructuredDataPlugin`, and `UnixSignals`.
- It delegates target-specific work to virtual/plugin hooks such as `DoLaunch`, `DoAttachToProcessWithID`, `DoAttachToProcessWithName`, `DoConnectRemote`, `DoLoadCore`, `DoResume`, `DoHalt`, `DoDetach`, `DoDestroy`, `DoReadMemory`, `DoWriteMemory`, `DoGetMemoryRegionInfo`, `DoReadMemoryTags`, `DoWriteMemoryTags`, `DoWill*`, `Did*`, `Will*`, and `RefreshStateAfterStop`.
- It uses LLVM support for atomics, `StringRef`, `Expected`/errors, `ScopeExit`, `call_once`, logging, time formatting, alignment, and container/range helpers.
- Host dependencies include `Host`, `ThreadLauncher`, `Terminal`, `Pipe`, `ConnectionFileDescriptor`, `SelectHelper`, filesystem/platform installation, and process discovery via `Platform`.
- Expression and utility-call paths depend on scratch type systems, `CompilerType`, `EvaluateExpressionOptions`, `DiagnosticManager`, `UtilityFunction`, and target language/type-system plugins.

## Risks And Edge Cases

- Event ordering is delicate. Public and private states can diverge, hijacked listeners can delay public run-lock transitions, and `DoOnRemoval` intentionally mutates state only at specific event-removal phases.
- Run-lock correctness depends on every early lifecycle path restoring stopped state. Several detach/destroy/halt paths explicitly unlock the public run lock to avoid stranded writer locks after interrupted teardown.
- `RunThreadPlan` has many early-break paths rather than direct returns because cleanup must restore private-state-thread overrides, plan state, selected thread/frame, and rebroadcast terminal events. Pending events on the hijack listener are treated as setup errors.
- `RunThreadPlan` timeout logic has tricky retry behavior: first one-thread timeout may switch to all threads, halt races can receive restarted stop events, and vfork stop-on-fork is deferred until vforkdone to avoid leaving software breakpoints disabled while parent/child share address space.
- Breakpoint correctness depends on delayed breakpoint cache semantics. Logical enabled state can differ from physical inferior state until flushing; writes overlapping software breakpoints must update saved opcode bytes rather than inferior trap bytes.
- Memory APIs frequently ABI-fix addresses. Incorrect ABI or address-mask handling would affect reads, writes, memory-region traversal, indirect-function resolution, and tag operations.
- `ReadMemoryRanges` documents a FIXME: `ReadMemoryFromInferior` promises zero on errors but may not, so callers manually zero failed ranges after checking `Status`.
- `ReadCStringFromMemory(char*)` uses `strlen` on a buffer filled by inferior memory reads after pre-zeroing the destination; behavior relies on zero initialization and bounded cache-line reads.
- `CanJIT` calls `DeallocateMemory` even after failed allocation, passing the returned invalid/failed address; this relies on allocated-memory-cache behavior to safely reject it.
- `SaveOffRegionsWithStackPointers` calls `process.GetABI()->GetRedZoneSize()` without a null check in this visible chunk, so callers likely assume ABI availability before core-save range calculation.
- Structured-data plugin mapping stores `StringRef` keys derived from supported type strings; this is safe only if insertion into `std::map<std::string-like?>` owns/copies as declared in the header. The exact map key type is outside this chunk.

## Unresolved Cross-Chunk References

- The chunk ends while implementing core-file save range helpers. `GetCoreFileSaveRangesStackOnly`, `GetUserSpecifiedCoreFileSaveRanges`, `Process::CalculateCoreFileSaveRanges`, `Process::CalculateCoreFileThreadList`, and `Process::SetAddressableBitMasks` start or finish after line 7080 and must be covered by the next chunk.
- Many key `Process` virtual hooks are declared in headers and implemented by platform/plugin subclasses outside this file: launch/attach/resume/halt/detach/destroy, memory access, memory tags, core loading/saving, signal behavior, structured-data configuration, and memory-region discovery.
- `ProcessEventData` field declarations and helper methods such as `SetRestarted`, `SetInterrupted`, `SetUpdateStateOnRemoval`, and restart-reason storage are in `lldb/Target/Process.h`.
- `DelayedBreakpointCache::RemoveSite`, `ShouldUseDelayedBreakpoints`, `SetBreakpointSiteEnabled`, `UpdateBreakpointSites` declarations, and `BreakpointSiteToActionMap` typing are defined in the class/header context outside the visible implementation.
- `UtilityFunctionScope`, `ProcessEventHijacker`, run-lock helpers, `SetPublicRunLockToRunning/Stopped`, `SetPrivateRunLockToRunning/Stopped`, `ForceNextEventDelivery`, `PrivateStateThread` internals, and stop/resume mod-id types are referenced here but defined in headers or other chunks.
- The generated property enums and defaults come from `TargetProperties.inc` and `TargetPropertiesEnum.inc`, so exact property metadata is not visible in this source chunk.
